# Symphony Cloud Deployment Plan

This document is the plan for deploying Symphony to a new dedicated GCP
project (`wildfire-agents-1001`) and a new GKE cluster. It is the
deliverable for [BOT-224]. No code lands here yet; this file is the
agreed-upon shape of the work, broken down per repository.

## 1. Goals and constraints

### 1.1 Goals

- Run the Elixir Symphony service in production on GKE.
- Isolate Symphony from existing Wildfire workloads in its own GCP
  project (`wildfire-agents-1001`) and its own GKE cluster.
- Operate Symphony under a dedicated GCP service account whose GCP-side
  capabilities are read-only.
- Operate Symphony's GitHub access under a dedicated GitHub identity
  whose repository capabilities are read-only.
- Eliminate any dependency on operator-machine tooling (e.g. the local
  `proj` CLI). The deployed service must be self-contained.

### 1.2 Constraints carried through from the issue

- New GCP project: `wildfire-agents-1001`. Follows the existing
  `wildfire-<role>[-dev]-1001` naming convention.
- GCP runtime service account: read-only. Mechanically this means the
  service account does **not** hold `roles/storage.objectAdmin`,
  `roles/artifactregistry.writer`, `roles/cloudsql.*`, write roles on
  Secret Manager, etc. The bindings it does receive are limited to
  `roles/logging.logWriter`, `roles/monitoring.metricWriter`,
  `roles/secretmanager.secretAccessor` (read of own secrets), and any
  read roles required to inspect its own GKE workload (e.g.
  `roles/container.viewer` for self-introspection if needed).
- GitHub runtime identity: read-only. See
  [§7 "Read-only" semantics](#7-read-only-semantics) — Symphony's
  agent-side flow does need to push branches and open PRs, which is a
  write. The plan resolves this by separating the **Symphony service
  identity** (read-only) from the **agent's own delegated credentials**
  (which retain write to repositories the agents work on).
- No reliance on operator-local tooling. The deployed Symphony reads
  configuration from `WORKFLOW.md` baked into the container image and
  resolves all Linear/GitHub/Codex credentials from Secret Manager
  (mounted via the Secrets Store CSI driver).

## 2. Repository inventory

| Repo | Role in this deployment |
|---|---|
| `symphony` | Container image (Elixir/OTP service), production `WORKFLOW.md` profile, CI to build and push the image, deployment docs (this file). |
| `terraform-infrastructure` | New workspace `gcp-wildfire-agents-1001` — creates the GCP project, VPC, GKE cluster, Artifact Registry, Secret Manager, log sinks, alert channels. |
| `terraform-access-control` | New workspace `acl-agents` — owns the IAM bindings, custom roles, service accounts, and PAM entitlements for `wildfire-agents-1001`. |
| `terraform-kubernetes` | New workspace `k8s-agents` — owns the K8s resources inside the cluster (namespace, ServiceAccount, Deployment / StatefulSet, Secrets-Store CSI provider, ingress if any). |
| `terraform-git` | New GitHub team for the Symphony bot identity, repository ACL update on `wildlink/symphony` to grant read, org secrets needed for GitHub Actions Workload Identity Federation into `wildfire-agents-1001`. |

## 3. Architecture decisions (this plan picks one of each)

### 3.1 Single-pod local Codex vs. SSH workers

Symphony supports two execution modes today (see `elixir/lib/symphony_elixir/ssh.ex`
and `elixir/test/support/live_e2e_docker/Dockerfile`):

- **Local mode:** Symphony spawns `codex app-server` as a subprocess in the
  same container.
- **Worker mode:** Symphony connects to remote workers over SSH and runs
  `codex app-server` there.

**Decision:** Start with **local mode**, one Symphony pod, one Codex
subprocess per active issue. Rationale:

- Simpler: no separate StatefulSet of worker pods.
- The existing `live_e2e_docker/Dockerfile` already proves a single
  container image (`node:20-bookworm-slim` + `@openai/codex`) that
  runs both `sshd` and Codex; we collapse that into "Codex only,
  invoked locally" for the Symphony container.
- Capacity: `agent.max_concurrent_agents: 10` in `WORKFLOW.md` becomes
  a per-pod limit; horizontal scale-out (worker pods) is a follow-up.

A worker-mode follow-up is captured in §8 as a candidate sub-issue.

### 3.2 Deployment vs. StatefulSet

Symphony keeps work-in-progress on disk under `workspace.root`
(`~/code/symphony-workspaces` in dev). A mid-run pod restart that loses
that directory means each in-flight issue restarts from a fresh
worktree. Symphony already handles this — the workflow polls Linear,
recreates workspaces, and resumes — but the cost is "redo whatever the
agent had built locally."

**Decision:** Use a `StatefulSet` with **one replica** and a PVC
mounted at `/var/symphony/workspaces`. Rationale:

- A `StatefulSet` gives the pod stable identity, which we need for
  exactly-one orchestrator semantics (Symphony's Linear poll must not
  double-claim issues).
- The PVC survives pod restarts so a recycle during an agent turn
  doesn't drop the worktree.
- One replica avoids the libcluster work required to make two Symphony
  pods share-nothing-safely (see §3.3).

### 3.3 Clustering / HA

**Decision:** Single replica. Do **not** introduce `libcluster` /
`peerage` clustering in this phase. Rationale:

- Linear-as-source-of-truth + idempotent workspace creation means an
  outage is recoverable by restart, not by failover.
- Two-pod HA would require coordinating "who polls Linear next" via
  Linear-level locking (state transitions to `In Progress`) or
  external lease. Worth doing later; not on the critical path for
  first-deploy.
- An explicit `PodDisruptionBudget` with `maxUnavailable: 0` plus a
  scheduled maintenance window keeps disruption controlled.

### 3.4 Persistent volume sizing

`PersistentVolumeClaim` of `200Gi` on `premium-rwo` (GCE-PD SSD).
Sizing rationale:

- ~10 concurrent workspaces.
- Worst-case clone size today is ~5 GiB (large monorepo with full
  history). `--depth 1` clones in `hooks.after_create` keep this much
  smaller, but reserve headroom.
- A CronJob in the same namespace (see §6.4) prunes workspaces older
  than 24h that are not associated with an active Linear issue.

### 3.5 Networking

- GKE cluster `agents` is **private** (private nodes, private control
  plane endpoint with authorized networks for the Terraform Cloud
  egress IPs + corporate VPN egress).
- Cloud NAT on the cluster's subnet for outbound traffic to
  `api.openai.com`, `api.linear.app`, and `github.com`.
- No inbound exposure for the Symphony service itself. The optional
  Phoenix dashboard (`--port` flag) is reachable only through an
  internal load balancer (`networking.gke.io/internal: true`) +
  IAP-fronted ingress for human operators on the corporate VPN.
- Kubernetes `NetworkPolicy`: default-deny egress, then allowlist
  egress to the three FQDNs above plus DNS. (Cilium FQDN policy if
  the cluster runs Cilium; otherwise CIDR-based allowlist refreshed
  by a sidecar.)

## 4. terraform-infrastructure changes

Target file: `workspace.tf`, add a new top-level env key.

```hcl
gcp-wildfire-agents-1001 = {
  # Mirror the structure used by gcp-wildfire-marketing-1001 except where
  # noted. Diffs that are intentional (vs. just copy-paste from marketing):
  prefix         = "agents-"
  flavor         = "prod"
  project        = "wildfire-agents-1001"
  location       = "us-central1"

  alert_channels = [local.pagerduty["gcp-wildfire-agents-1001"]]

  # No Cloud SQL: Symphony has no database. Set every entry under
  # database_cluster to local.dummyDb to keep schema parity with other
  # workspaces.
  database_cluster = {
    fire = local.dummyDb
    marketing = local.dummyDb
    stats = local.dummyDb
    shorturl = local.dummyDb
    warehouse = local.dummyDb
  }

  # No Pub/Sub: Symphony has no asynchronous bus today. Empty topics.
  pubsub = {
    topics = []
    subscriptions = []
  }

  # One private GKE cluster, single small node pool. Tuned for Codex
  # workloads — each codex subprocess is bursty CPU + ~2 GiB RAM.
  gke_clusters = [
    {
      cluster_name             = "agents"
      location                 = "us-central1-a"
      network                  = "agents"
      private                  = true
      networking_mode          = "VPC_NATIVE"
      enable_workload_identity = true
      enable_csi_driver        = true
      managed_prometheus       = true
      enable_autopilot         = false
      enable_shielded_nodes    = true
      encrypt_application_secrets = true
      # node pool: single pool, n2d-standard-4, min 1 max 3.
      # see workspace.tf for full structure
    }
  ]

  # One Artifact Registry for Symphony container images.
  artifact_registries = {
    containers = {
      format   = "DOCKER"
      location = "us-central1"
    }
  }

  # Secrets used by Symphony at runtime. Values are populated via the
  # GCP console (or `gcloud secrets versions add`) post-apply.
  secret_manager_secrets = [
    "symphony-linear-api-key",
    "symphony-codex-auth-json",
    "symphony-github-app-private-key",
    "symphony-github-app-id",
    "symphony-github-app-installation-id"
  ]

  # New PagerDuty notification channel for this project.
  pagerduty_channels = ["gcp-wildfire-agents-1001"]

  # log_sink_cluster matches the cluster name.
  log_sink_cluster = "agents"
}
```

Touched files:

- `workspace.tf`: add the env entry above; add notification-channel IDs
  for PagerDuty and Slack to the `pagerduty` and `slack` locals at the
  top of the file (channel IDs come from PagerDuty post-apply — a
  one-time manual step).
- `versions.tf`: no change; existing TF Cloud workspace tags
  (`gcp-infrastructure`) cover the new workspace.
- `secret_manager.tf` (new file, if Secret Manager isn't already
  modeled): use `google_secret_manager_secret` resources keyed by the
  `secret_manager_secrets` list above. Do **not** put values in
  Terraform. The follow-up "populate secrets" step is documented in
  §6.

Validation:

- `terraform plan` shows the new project, VPC, GKE cluster, Artifact
  Registry repo, and Secret Manager secrets.
- `terraform apply` succeeds; `gcloud projects describe
  wildfire-agents-1001` returns the project.
- `gcloud container clusters get-credentials agents --region us-central1
  --project wildfire-agents-1001` works.

## 5. terraform-access-control changes

Target file: `workspace.tf`, add a new env key `acl-agents`. Pattern
mirrors `acl-production`'s structure but with substantially fewer
bindings.

```hcl
acl-agents = {
  aws_enabled = false
  gcp_enabled = true

  project = "wildfire-agents-1001"

  custom_roles = {
    SymphonyRuntimeReader = [
      "serviceAccount:symphony-runtime@wildfire-agents-1001.iam.gserviceaccount.com"
    ]
    GitHubActionsCIMachine = [
      "serviceAccount:github-ci-sa-agents@wildfire-agents-1001.iam.gserviceaccount.com"
    ]
    terraform = [
      "serviceAccount:terraform-cloud-ci-agents@wildfire-agents-1001.iam.gserviceaccount.com"
    ]
    PAMRevoker = ["group:eng-devsecops-acl@wildfire-corp.com"]
  }

  iam_assignments = {
    # Runtime service account: write only logs and metrics.
    "roles/logging.logWriter"         = ["serviceAccount:symphony-runtime@wildfire-agents-1001.iam.gserviceaccount.com"]
    "roles/monitoring.metricWriter"   = ["serviceAccount:symphony-runtime@wildfire-agents-1001.iam.gserviceaccount.com"]
    "roles/cloudtrace.agent"          = ["serviceAccount:symphony-runtime@wildfire-agents-1001.iam.gserviceaccount.com"]

    # CI service account: image push only (and to its own repo).
    "roles/artifactregistry.writer"   = ["serviceAccount:github-ci-sa-agents@wildfire-agents-1001.iam.gserviceaccount.com"]

    # Terraform CI service account: full owner inside this project only
    # (matches the pattern used in acl-production).
    "roles/owner"                     = ["serviceAccount:terraform-cloud-ci-agents@wildfire-agents-1001.iam.gserviceaccount.com"]

    # Human read access for ops.
    "roles/container.clusterViewer"   = ["group:eng-devsecops-acl@wildfire-corp.com", "group:eng-platform-acl@wildfire-corp.com"]
    "roles/logging.viewer"            = ["group:eng-devsecops-acl@wildfire-corp.com", "group:eng-platform-acl@wildfire-corp.com"]
    "roles/monitoring.viewer"         = ["group:eng-devsecops-acl@wildfire-corp.com", "group:eng-platform-acl@wildfire-corp.com"]
  }

  sa_iam_assignments = {
    # Workload Identity binding: KSA `symphony` in namespace `symphony`
    # impersonates the runtime GSA.
    "symphony-runtime@wildfire-agents-1001.iam.gserviceaccount.com" = {
      "roles/iam.workloadIdentityUser" = [
        "serviceAccount:wildfire-agents-1001.svc.id.goog[symphony/symphony]"
      ]
    }

    # Workload Identity Federation: GitHub Actions OIDC -> github-ci-sa-agents.
    "github-ci-sa-agents@wildfire-agents-1001.iam.gserviceaccount.com" = {
      "roles/iam.workloadIdentityUser" = [
        # principalSet uses the WIF pool/provider provisioned in
        # terraform-infrastructure (see §6.1.b).
      ]
    }

    # Per-secret accessor bindings: runtime SA can read only the
    # symphony-* secrets, not the whole project's Secret Manager.
    # Defined in google-cloud-iam/bindings/secret/*.
  }

  service_accounts = [
    {
      account_id   = "symphony-runtime"
      description  = "Runtime SA for Symphony in GKE - read-only on GCP"
      disabled     = false
      display_name = "Symphony Runtime"
    },
    {
      account_id   = "github-ci-sa-agents"
      description  = "GitHub Actions CI machine SA for image push"
      disabled     = false
      display_name = "GitHub CI for Symphony"
    },
    {
      account_id   = "terraform-cloud-ci-agents"
      description  = "Terraform Cloud CI/CD"
      disabled     = false
      display_name = "Terraform Cloud CI/CD"
    }
  ]

  pam_entitlements = [
    # Human escalation entitlements — DevSecOps only — for emergency
    # write access (e.g. mutating the cluster, rotating secrets).
  ]
}
```

`SymphonyRuntimeReader` custom role definition (added under
`google-cloud-iam/roles/`):

```
"resourcemanager.projects.get",
"secretmanager.versions.access",        # bind per-secret via condition
"secretmanager.versions.list",          # bind per-secret via condition
"logging.logEntries.create"
```

Validation:

- `terraform plan` shows new SAs and bindings only — no destructive
  changes on other workspaces.
- After apply, `gcloud iam service-accounts list --project
  wildfire-agents-1001` returns the three SAs.
- `gcloud projects get-iam-policy wildfire-agents-1001` shows only the
  bindings above.

## 6. terraform-kubernetes changes

### 6.1 New workspace `k8s-agents`

Target file: `workspace.tf`. Add a new env key keyed to the cluster
created by terraform-infrastructure. Bare minimum fields, derived from
`k8s-dev`'s structure:

```hcl
k8s-agents = {
  infrastructure_project = "gcp-wildfire-agents-1001"
  project                = "wildfire-agents-1001"
  cluster                = "agents"
  prefix                 = "agents-"
  flavor                 = "prod"
  notification_channels  = [local.workspace["notification_channels"]]

  features = {
    automatic_bucket_injection = false
    uses_priority_classes      = { enabled = false }
    uses_opensearch            = { enabled = false }
  }

  deployment_envs = {
    GOOGLE_CLOUD_PROJECT        = "wildfire-agents-1001"
    GOOGLE_CLOUD_PROJECT_NUMBER = "<filled-in-after-project-create>"
  }

  namespaces  = ["symphony"]
  certificates = []
  gateways     = {}
  ingresses    = {}   # see below: internal LB only
}
```

### 6.2 New StatefulSet manifest

Existing pattern in this repo is JSON-per-workload under `deployments/`
merged with `tools/templates/deployment.json`. There is no per-workspace
stateful set template registered for "Deployment-shaped" workloads, but
`stateful-sets/` already exists with its own templating
(`tools/templates/stateful_set.json`).

**Plan:** add `stateful-sets/symphony.json` describing the Symphony
service. The JSON follows the existing templated shape; the diff vs. an
existing stateful set is:

- `image`: `us-central1-docker.pkg.dev/wildfire-agents-1001/containers/symphony:<git-sha>` (CI updates the tag).
- `replicas`: `1`.
- `serviceAccountName`: `symphony` (created in §6.3).
- `disable_root`: false (Codex needs to run as a normal user with write
  access to the workspace volume).
- `resources`: `cpu: 2`, `memory: 4Gi` (room for one orchestrator + ~10
  Codex sessions; revisit after load testing).
- `extraSecretEnv`:
  - `LINEAR_API_KEY` from secret `symphony-linear-api-key` (via CSI).
  - `GITHUB_APP_ID`, `GITHUB_APP_INSTALLATION_ID`, `GITHUB_APP_PRIVATE_KEY` from
    secret `symphony-github-app-*`. Symphony's `hooks.after_create`
    derives an installation token via the GitHub App and uses it for
    HTTPS clone.
- `volumeMounts`:
  - PVC `symphony-workspaces` mounted at `/var/symphony/workspaces`.
    `WORKFLOW.md` sets `workspace.root: /var/symphony/workspaces`.
  - CSI volume mounted at `/var/symphony/secrets` (mirrors of the
    above Secret Manager secrets, useful for files like `auth.json`).
- `command`: `["/app/bin/symphony", "/app/WORKFLOW.md"]`.
- Liveness probe: HTTP GET `/api/v1/state` on the Phoenix port (the
  `--port` flag must be set on by default in the cloud profile).
  Initial delay 30s, period 10s.
- Readiness probe: HTTP GET `/api/v1/state`, the same.
- Lifecycle preStop hook: `["/app/bin/symphony", "stop"]` (graceful
  shutdown — see §6.7).
- `terminationGracePeriodSeconds`: 600 (let in-flight Codex turns
  finish; max_turns × per-turn time bounded by Codex's own limits).

### 6.3 Kubernetes ServiceAccount and Workload Identity

Add `service_accounts/` entry (existing module under
`/tmp/bot-224-ref/terraform-kubernetes/service_accounts/main.tf`).
Annotate the KSA `symphony` (namespace `symphony`) with
`iam.gke.io/gcp-service-account = symphony-runtime@wildfire-agents-1001.iam.gserviceaccount.com`
so the pod authenticates to GCP as the read-only runtime SA via
Workload Identity (binding is in `terraform-access-control`, §5).

### 6.4 Workspace garbage collection CronJob

Add `cronjobs/symphony-workspace-gc.json`:

- Schedule: `0 */6 * * *` (every 6h).
- Command: a small script (bundled in the Symphony image) that lists
  active Linear issues, lists subdirectories under
  `/var/symphony/workspaces`, and removes directories that are not
  associated with an active issue and were modified more than 24h ago.
- Service account: same `symphony` KSA so it can read Linear via the
  shared secret.

### 6.5 PodDisruptionBudget

Add `pdb/symphony.json` (if the repo has a PDB module — if not, this
becomes a new JSON-templated resource type, since the agents cluster is
the first place Symphony lives and we want to make node drains
explicit):

- `minAvailable: 1`.
- `selector.matchLabels.run: agents-symphony`.

### 6.6 NetworkPolicy

Add `network_policies/symphony.json`:

- Default-deny egress; default-deny ingress.
- Allow egress to:
  - `api.openai.com:443`
  - `api.linear.app:443`
  - `github.com:443` (HTTPS clone)
  - `api.github.com:443`
  - `*.linear.app:443` (graphql endpoint variation)
  - DNS to kube-dns.
  - Secret Manager / GKE control plane endpoints (cluster-internal).
- Allow ingress from the internal LB only.

### 6.7 Graceful shutdown

Symphony's existing `AgentRunner` does not have a documented SIGTERM
handler. Two options:

- (Lightweight) Wrap `iex` / mix release with `trap_exit: true` on
  the `Orchestrator` GenServer. On SIGTERM, the supervisor sends
  shutdown to all `AgentRunner` children with a 300s grace period.
- (Cleaner) Add a `mix workspace.shutdown` task that signals the
  orchestrator to stop dispatching new turns and wait for in-flight
  turns to drain.

The cleaner option is in scope for the Symphony repo follow-up
(§7); this plan just commits to setting
`terminationGracePeriodSeconds: 600` so the workspace.before_remove
hook gets time to finish.

Validation:

- `terraform plan` on `k8s-agents` shows only additions.
- After apply, `kubectl -n symphony get sts,pvc,svc` lists the new
  resources.
- `kubectl -n symphony logs symphony-0` shows Symphony booting and
  authenticating to Linear.

## 7. terraform-git changes

The plan calls for **two distinct GitHub identities**, see §1.2:

### 7.1 Symphony service identity (GitHub App, read-only)

- New GitHub App `wildlink-symphony-service` (created manually in
  GitHub's UI; can't be terraform'd today).
- Permissions: `Contents: Read`, `Metadata: Read`, `Pull requests:
  Read`. Nothing else.
- Installed on the `wildlink` org, scoped to a single repository
  (`wildlink/symphony`) for now.
- App ID, installation ID, and private key go into Secret Manager as
  `symphony-github-app-id`, `symphony-github-app-installation-id`,
  `symphony-github-app-private-key`.
- Symphony uses this App identity for org/repo metadata queries (e.g.
  listing repos, checking branch existence) that don't need write.

### 7.2 Agent delegated credentials (per-issue branch push)

The agents that run inside Symphony need to push to feature branches
on the repositories they're working on. This is **not** the Symphony
service identity. Two options:

- **Option A (recommended):** Each agent run obtains a short-lived
  installation token from a **second** GitHub App
  (`wildlink-symphony-agent`) with `Contents: Write`, `Pull requests:
  Write` on a configurable allowlist of repositories. Symphony mints
  the token at workspace setup time via `hooks.after_create`.
- **Option B:** A single classic PAT on a bot user (`@symphony-bot`)
  with write access to the allowlist. Simpler but ties writes to a
  long-lived secret.

**Decision:** Option A. The agent App's installation can be modified
through GitHub UI / terraform to add/remove repos without rotating
secrets.

### 7.3 terraform-git diffs

- New JSON under `teams/`: `symphony-bots.json` — a team that owns
  Symphony-managed automation accounts.
- New JSON under `repositories/`: update `symphony.json` to grant the
  `symphony-bots` team `pull` permission. (Read-only confirms the
  service identity can read but not push.)
- New entries in `snowflakes.tf` for the two GitHub Apps if/when the
  `integrations/github` provider gains coverage. Until then, document
  the manual-creation step in `tools/README.md`.
- Org secrets needed by GitHub Actions (image build/push):
  - `WIF_PROVIDER_AGENTS` — the Workload Identity Provider resource
    name created in `terraform-infrastructure`.
  - `WIF_SERVICE_ACCOUNT_AGENTS` —
    `github-ci-sa-agents@wildfire-agents-1001.iam.gserviceaccount.com`.

Validation:

- `terraform plan` in `terraform-git` shows the team and repository
  ACL changes only.
- After the two GitHub Apps are installed, `gh api
  app/installations` (using the App's JWT) returns them.

## 8. symphony repo changes

The wildlink fork of `openai/symphony` (private:
`wildlink/symphony`) is where deployment-specific changes land.
Nothing from this section should be PR'd upstream to OpenAI's repo.

### 8.1 Container image

Add `elixir/Dockerfile` (multi-stage):

- Stage 1: `elixir:1.19.5-otp-28-alpine` for compile (matches
  `elixir/mise.toml`).
- Stage 2: `alpine:3.20` runtime with `git`, `openssh-client`, `ca-certificates`, and the
  Codex CLI (`npm install --global @openai/codex`, mirroring
  `test/support/live_e2e_docker/Dockerfile`).
- Copy the Mix release into `/app`.
- Copy the production `WORKFLOW.md` into `/app/WORKFLOW.md`.
- Default entrypoint: `/app/bin/symphony /app/WORKFLOW.md --port 4000`.
- Image runs as UID 1000 (`symphony` user), HOME=`/var/symphony`,
  with `/var/symphony/workspaces` writable.

### 8.2 Cloud `WORKFLOW.md` profile

Add `elixir/WORKFLOW.cloud.md` (copied into the image as
`/app/WORKFLOW.md`). Differences vs. the in-repo dev WORKFLOW.md:

- `workspace.root: /var/symphony/workspaces`.
- `tracker.api_key: $LINEAR_API_KEY` (from Secret Manager via
  CSI-mounted env).
- `hooks.after_create`: clones via HTTPS using a short-lived
  installation token derived from the agent App. Pseudocode:
  ```
  TOKEN=$(/app/bin/github_installation_token \
    --app-id "$GITHUB_AGENT_APP_ID" \
    --installation-id "$GITHUB_AGENT_INSTALLATION_ID" \
    --private-key /var/symphony/secrets/github-app-private-key)
  git clone --depth 1 \
    "https://x-access-token:$TOKEN@github.com/$SOURCE_REPO_FULL_NAME.git" .
  ```
  The `github_installation_token` helper is a small Mix escript added
  in this same change.
- `codex.command`: same as dev, but no `shell_environment_policy.inherit=all`
  (we explicitly enumerate the inherited variables instead).
- `agent.max_concurrent_agents: 10`.
- `server.port: 4000` enabled by default.

### 8.3 CI workflow

Add `.github/workflows/build-and-push.yml`:

- Trigger: push to `main` (the wildlink default branch), tagged commits.
- Steps:
  1. `google-github-actions/auth@v2` with the WIF provider/SA.
  2. `gcloud auth configure-docker us-central1-docker.pkg.dev`.
  3. `docker buildx build --push` to
     `us-central1-docker.pkg.dev/wildfire-agents-1001/containers/symphony:<sha>`.
  4. (Optional) Open a PR against `terraform-kubernetes` bumping the
     image tag in `stateful-sets/symphony.json`. This is the "GitOps"
     loop; can be deferred to a follow-up.

### 8.4 Documentation

This file (`elixir/docs/cloud-deployment-plan.md`) is the plan.
Companion runbook documents go in a follow-up:

- `elixir/docs/cloud-runbook.md` — how to roll a new image, how to
  rotate secrets, how to drain a node.
- `elixir/docs/cloud-secrets.md` — every secret name, what's in it,
  how to populate it.

## 9. Bootstrap sequence

Strict ordering — each step depends on the prior step's apply having
landed.

| # | Repo | Action | Why this order |
|---|---|---|---|
| 1 | `terraform-git` | Add `symphony-bots` team; update `repositories/symphony.json` to grant read; install the two GitHub Apps in the wildlink org (manual). Add `WIF_*` org secrets after step 3. | Org-level scaffolding has no GCP dependencies and can land first. |
| 2 | `terraform-infrastructure` | Apply `gcp-wildfire-agents-1001`. Creates the project, VPC, GKE cluster, Artifact Registry, Secret Manager secrets (empty), PagerDuty + Slack channels, Workload Identity Federation pool for GitHub Actions. | All later steps reference resources here (project number, cluster, WIF pool). |
| 3 | _Manual_ | Populate Secret Manager values: `symphony-linear-api-key` (from the Linear bot user's PAT), `symphony-codex-auth-json` (the OpenAI Codex auth file), `symphony-github-app-*` (App credentials from step 1). Also record the project number into `terraform-kubernetes`'s `k8s-agents` env block. | TF doesn't own the secret payloads; they must exist before the deployment tries to mount them. |
| 4 | `terraform-access-control` | Apply `acl-agents`. Creates the SAs, binds runtime SA to logging/metrics/secret-accessor, sets up Workload Identity bindings for both `symphony` KSA → `symphony-runtime` GSA and GitHub WIF pool → `github-ci-sa-agents`. | Needs the project and SAs from step 2; needs the WIF pool to bind. |
| 5 | `symphony` | Land the Dockerfile, the cloud `WORKFLOW.md`, the CI workflow. First green CI run pushes an initial image. | Need WIF + Artifact Registry + GSA from steps 2 and 4 before CI can push. |
| 6 | `terraform-kubernetes` | Apply `k8s-agents`. Creates namespace, KSA, PVC, StatefulSet (pulling the image pushed in step 5), CronJob, NetworkPolicy, PDB. | Pod won't start until the image exists in Artifact Registry. |
| 7 | _Manual_ | `kubectl -n symphony logs symphony-0` — verify Symphony boots, polls Linear, and dispatches a test issue end-to-end on a disposable Linear ticket. | Acceptance check. |

Rollback at any step is `terraform destroy` on the workspace just
applied, in reverse order. The project itself supports `lien` (delete
protection) to require manual override before project deletion.

## 10. Acceptance criteria

- [ ] Workspaces `gcp-wildfire-agents-1001`, `acl-agents`, `k8s-agents`
      exist in Terraform Cloud and have green plans.
- [ ] `wildfire-agents-1001` GCP project exists. Project number recorded.
- [ ] GKE cluster `agents` is reachable; `kubectl get nodes` returns
      at least one node.
- [ ] Artifact Registry repository `containers` exists and the CI SA can
      push.
- [ ] Secret Manager has the five `symphony-*` secrets populated.
- [ ] `symphony-runtime` SA exists, has only the four read/write-logs
      bindings listed in §5, and the runtime KSA `symphony` impersonates
      it via Workload Identity.
- [ ] GitHub App `wildlink-symphony-service` is installed read-only on
      `wildlink/symphony`.
- [ ] StatefulSet `symphony-0` is Running. `kubectl -n symphony exec
      symphony-0 -- /app/bin/symphony rpc 'IO.puts(:ok)'` returns `:ok`.
- [ ] An ad-hoc Linear test issue placed in `In Progress` causes a
      workspace to appear under `/var/symphony/workspaces` and an
      end-to-end agent run to complete.
- [ ] No reference to `proj`, `~/git/wildlink`, or operator-local paths
      remains in the deployed image's `WORKFLOW.md`.

## 11. "Read-only" semantics

This is the highest-uncertainty area of the plan and the most likely
place to need a human ruling before §1's apply order begins.

The issue body asks for **a read-only service account in GCP and a
read-only account in GitHub**. Taken literally, Symphony's agents could
not push branches, which makes the product useless. The plan resolves
the apparent contradiction as follows:

- **GCP side:** the runtime GSA is genuinely read-only on Google's APIs
  (`logWriter`, `metricWriter`, `secretAccessor` to its own five
  secrets, nothing else). It can't escalate inside GCP because nothing
  is granted to it that would let it.
- **GitHub side:** the **Symphony service identity** (the App used by
  Symphony's own polling and metadata calls) is read-only. The
  **agent's per-run credentials** retain `Contents: Write` and `Pull
  requests: Write` on a narrow allowlist of repositories — this is the
  minimum needed to deliver value. The token is short-lived (1h
  installation token), scoped per-run, and never persisted to disk.

If the reviewer intended "no writes anywhere, ever," that's a different
product, and the right next step is to scope down the agent App's
permissions to `Pull requests: Read` and require a human to push
branches manually. Flag this in the PR review.

## 12. Out of scope (defer)

- Multi-replica HA with libcluster.
- Worker mode (separate StatefulSet of SSH-fronted Codex pods).
- Per-issue billing / cost attribution.
- A separate `wildfire-agents-dev-1001` GCP project for testing the
  deployment itself. The current plan tests in production-like
  conditions on `wildfire-agents-1001` using disposable Linear
  projects (matching how `make e2e` works today).
- Migration tooling for moving existing in-flight issues from the
  operator's laptop into the cloud deployment.

[BOT-224]: https://linear.app/wildfire-systems/issue/BOT-224/plan-for-deploying-symphony-to-the-cloud
