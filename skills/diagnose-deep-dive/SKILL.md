---
name: diagnose-deep-dive
description: Perform a deep-dive root-cause analysis on a specific failing resource identified by the triage sweep. Given a Kustomization, HelmRelease, Source, or Pod, this skill runs layered GitOps-aware diagnostics: full error extraction, source readiness, dependency chain (upstream and downstream), postBuild substitution variable checks, namespace and NetworkPolicy inspection, pod-level logs, and comparison against the GitOps repository configuration. Produces a structured finding with a plain-language root cause and blast radius summary.
---

# Diagnose Deep-Dive Skill

## Entry Contract

**Input:** A resource identifier from the triage report — a number (`3`), a resource name (`HelmRelease/postgres-operator`), or a fully qualified form (`HelmRelease/postgres-operator (keos-datastores)`).

**First action:** Resolve the resource **kind**, **name**, and **namespace**. If a triage number was given, map it to the corresponding resource from the triage context. Then select the applicable phases from the dispatch table and run them.

---

## Resource-Type Dispatch

Run only the phases that apply to the failing resource type. Within a phase batch, run all commands in parallel.

| Resource type | Phases |
|---|---|
| `Kustomization` | D1 · D2 · D3 · D4 · D5 · D6 (if workloads present) · D7 · D8 |
| `HelmRelease` | D1 · D2 (chart source) · D3 (parent Kustomization) · D4 (helm values) · D5 · D6 · D7 · D8 |
| `GitRepository` / `HelmRepository` / `OCIRepository` | D1 · D4 (auth secret) · D7 |
| `Pod` | D1 · D6 · D5 (network) · D3 (owner chain) |
| **Stratio Operator / CR** | D1 · D2 · D3 · D4 · D5 · D6 · D7 · D8 **+ Operator Extension (see below)** |
| **System Service** | D1 · D2 · D3 · D4 · D5 · D6 · D7 · D8 **+ System Services Extension (see below)** |

### Domain detection — check in this order

1. **Stratio Operator Domain:** namespace is `keos-datastores` or matches `*-datastores`, OR resource kind/name matches a Stratio operator (`postgres-operator`, `opensearch-operator`, `kafka-operator`, `hdfs-operator`) or CR (`PgCluster`, `PgBouncer`, `PgBackupRepository`, `PgBackup`, `OsCluster`, `Kafka`, `HdfsCluster`, …). → Follow **Operator Domain Extension**.

2. **System Services Domain:** namespace matches `keos-*` (any `keos-` prefixed namespace that is NOT `keos-datastores`), OR the Kustomization's `spec.path` points to `keos-system-services`. → Follow **System Services Extension**.

3. **Generic:** everything else. → Run D1–D8 only.

---

## Diagnostic Phases

### D1 — Full Error Extraction  *(all resource types)*

Pull the **complete, untruncated** failure message and the most recent events. Run all three in parallel:

```bash
# Conditions block — untruncated
kubectl get <kind> <name> -n <ns> \
  -o jsonpath='{range .status.conditions[*]}{.type}{"\t"}{.status}{"\t"}{.reason}{"\n"}{.message}{"\n---\n"}{end}'

# Full describe (events included)
kubectl describe <kind> <name> -n <ns>

# Events scoped to this object
kubectl get events -n <ns> \
  --field-selector=involvedObject.name=<name> \
  --sort-by='.lastTimestamp'
```

**What to look for:**
- The `Ready=False` condition `message` field is the primary signal — always show it in full.
- For Kustomizations, the `ReconciliationFailed` reason usually contains the exact kustomize or substitution error.
- For HelmReleases, `InstallFailed` / `UpgradeFailed` reasons include the Helm error string.
- Events often show *repeated* failures with timestamps that help distinguish transient from persistent issues.

---

### D2 — Source & Revision Check  *(Kustomization, HelmRelease)*

Verify the upstream source the resource reads from is healthy and at the expected revision.

```bash
# --- Kustomization: check its GitRepository ---
# Get sourceRef
kubectl get kustomization <name> -n <ns> \
  -o jsonpath='{.spec.sourceRef.kind}{"\t"}{.spec.sourceRef.name}{"\t"}{.spec.sourceRef.namespace}'

# Check the GitRepository status
kubectl get gitrepository <source-name> -n <source-ns:-flux-system> \
  -o jsonpath='ready={.status.conditions[?(@.type=="Ready")].status} revision={.status.artifact.revision} url={.spec.url}'

# --- HelmRelease: check its HelmRepository and chart spec ---
# Get chart sourceRef
kubectl get helmrelease <name> -n <ns> \
  -o jsonpath='sourceRef={.spec.chart.spec.sourceRef.kind}/{.spec.chart.spec.sourceRef.name} chart={.spec.chart.spec.chart} version={.spec.chart.spec.version}'

# Check the HelmRepository
kubectl get helmrepository <repo-name> -n <repo-ns> \
  -o jsonpath='ready={.status.conditions[?(@.type=="Ready")].status} url={.spec.url}'
```

**What to look for:**
- `ready=False` on the source means the HelmRelease or Kustomization cannot fetch new content regardless of its own config.
- A `revision` mismatch between the source and the Kustomization's `status.lastAppliedRevision` means the reconciliation is stuck on an old revision.
- For HelmReleases, if the chart `version` is a wildcard (e.g., `1.2.*`) and the HelmRepository is unreachable, the controller cannot resolve which chart to pull.

---

### D3 — Dependency Chain Upward  *(Kustomization; for HelmRelease → find parent Kustomization)*

Trace what this resource depends on and surface any upstream failures.

```bash
# --- Kustomization: list dependsOn and check each ---
# Get the dependsOn list
kubectl get kustomization <name> -n <ns> \
  -o jsonpath='{range .spec.dependsOn[*]}{.namespace}{"\t"}{.name}{"\n"}{end}'

# For each listed dependency, check its Ready condition in one batch:
kubectl get kustomizations.kustomize.toolkit.fluxcd.io \
  <dep1-name> -n <dep1-ns> \
  <dep2-name> -n <dep2-ns> \
  -o jsonpath='{range .items[*]}{.metadata.namespace}/{.metadata.name}{"\t"}{.status.conditions[?(@.type=="Ready")].status}{"\t"}{.status.conditions[?(@.type=="Ready")].reason}{"\t"}{.status.conditions[?(@.type=="Ready")].message}{"\n"}{end}'
# (If kubectl does not support multi-resource across namespaces this way, run one get per dependency)

# --- HelmRelease: find the Kustomization that manages it ---
# The parent Kustomization is typically in flux-system and its spec.path points to the
# overlay that contains this HelmRelease. Look for Kustomizations whose path matches
# the component structure (e.g. components/<name>/app/overlays/<provider>/<size>):
kubectl get kustomizations.kustomize.toolkit.fluxcd.io -A \
  -o jsonpath='{range .items[*]}{.metadata.namespace}{"\t"}{.metadata.name}{"\t"}{.spec.path}{"\n"}{end}' \
  | grep <component-keyword>
```

**What to look for:**
- If any upstream Kustomization has `Ready=False`, this resource is blocked by it — the root cause lives higher up the chain, not here.
- `DependencyNotReady` reason means the Kustomization is waiting for a dependency; the failure is in that dependency, not in this resource's own manifests.
- Cross-namespace `dependsOn` references are common: a Kustomization in `s000001-datastores` may depend on one in `flux-system` or `s000001-system`.

---

### D4 — Substitution Variables / Auth Secret / Helm Values

**For Kustomizations** — verify all `postBuild.substituteFrom` ConfigMaps and Secrets exist:

```bash
# List the substituteFrom references
kubectl get kustomization <name> -n <ns> \
  -o jsonpath='{range .spec.postBuild.substituteFrom[*]}{.kind}{"\t"}{.name}{"\t"}optional={.optional}{"\n"}{end}'

# For each ConfigMap listed: does it exist and what keys does it have?
kubectl get configmap <cm-name> -n <target-ns> --ignore-not-found \
  -o jsonpath='EXISTS keys={range $k,$v := .data}{$k}{" "}{end}'

# For each Secret listed: does it exist? (never decode values)
kubectl get secret <secret-name> -n <target-ns> --ignore-not-found \
  -o jsonpath='EXISTS keys={range $k,$v := .data}{$k}{" "}{end}'

# Also show the inline substitute variables (to cross-reference against missing keys)
kubectl get kustomization <name> -n <ns> \
  -o jsonpath='{.spec.postBuild.substitute}'
```

**For Sources (GitRepository, HelmRepository)** — check the referenced auth Secret:

```bash
# Get the secretRef name
kubectl get <gitrepository|helmrepository|ocirepository> <name> -n <ns> \
  -o jsonpath='secretRef={.spec.secretRef.name}'

# Verify the secret exists (do not dump values)
kubectl get secret <secret-name> -n <ns> --ignore-not-found \
  -o jsonpath='EXISTS type={.type} keys={range $k,$v := .data}{$k}{" "}{end}'
```

**For HelmReleases** — inspect effective values and release history:

```bash
# Current effective values (rendered by Flux)
helm get values <release-name> -n <ns> 2>/dev/null

# Release history (shows each install/upgrade attempt and its status)
helm history <release-name> -n <ns> --max 5 2>/dev/null

# HelmRelease valuesFrom references (ConfigMaps/Secrets injected into values)
kubectl get helmrelease <name> -n <ns> \
  -o jsonpath='{range .spec.valuesFrom[*]}{.kind}/{.name} optional={.optional}{"\n"}{end}'
```

**What to look for:**
- A **missing** (non-optional) ConfigMap or Secret in `substituteFrom` is one of the most common Kustomization failure causes — the controller cannot render manifests without completing variable substitution.
- A **missing auth Secret** for a GitRepository causes authentication failures that look like network errors.
- For HelmReleases, `valuesFrom` references to missing ConfigMaps/Secrets cause `InstallFailed` with a message about missing values.

---

### D5 — Namespace & Network Check  *(Kustomization, HelmRelease, Pod)*

```bash
# Namespace exists, phase, and Capsule tenant label
kubectl get namespace <ns> \
  -o jsonpath='name={.metadata.name} phase={.status.phase} capsule-tenant={.metadata.labels.capsule\.clastix\.io/tenant}'

# NetworkPolicies in the failing resource's namespace
kubectl get networkpolicies -n <ns> \
  -o custom-columns="NAME:.metadata.name,POD-SELECTOR:.spec.podSelector,POLICY-TYPES:.spec.policyTypes"

# For each policy that restricts ingress: show which namespaces/pods are allowed
kubectl get networkpolicies -n <ns> -o yaml | grep -A 20 "ingress:"

# If the resource depends on a component in a different namespace, also check
# that namespace's NetworkPolicies allow ingress from <ns>
kubectl get networkpolicies -n <dep-ns> -o wide
```

**What to look for:**
- A namespace that does not exist means the Kustomization that should create it has not reconciled yet — trace that Kustomization first.
- Missing `capsule.clastix.io/tenant` label means the namespace is not enrolled in the tenant — Capsule may be blocking resource creation.
- A NetworkPolicy that does not allow ingress from the pod's calling namespace will cause connection refused / timeout errors that surface as application-level failures, not Flux failures.

---

### D6 — Pod-Level Diagnostics  *(HelmRelease, Kustomization with workloads, Pod directly)*

```bash
# Find pods managed by the release (try both label selectors)
kubectl get pods -n <ns> -l app.kubernetes.io/instance=<release-name> --no-headers 2>/dev/null
kubectl get pods -n <ns> --no-headers  # fallback: all pods in namespace

# For each non-Running pod — run in parallel:
kubectl describe pod <pod-name> -n <ns>
kubectl logs <pod-name> -n <ns> --tail=100 2>/dev/null
kubectl logs <pod-name> -n <ns> --previous --tail=50 2>/dev/null

# Check volumes — do all referenced ConfigMaps and Secrets exist?
kubectl get pod <pod-name> -n <ns> \
  -o jsonpath='{range .spec.volumes[*]}vol={.name} cm={.configMap.name} secret={.secret.secretName}{"\n"}{end}'

# For each ConfigMap or Secret referenced in volumes:
kubectl get configmap <cm-name> -n <ns> --ignore-not-found -o jsonpath='EXISTS'
kubectl get secret <secret-name> -n <ns> --ignore-not-found -o jsonpath='EXISTS'
```

**What to look for:**
- `CrashLoopBackOff` → check logs (`--previous`) for the exit error.
- `Pending` → check `describe` for `FailedScheduling` events (resource pressure, node selectors, taints).
- `Init:Error` or `Init:CrashLoopBackOff` → init container failure; check `kubectl logs <pod> -c <init-container-name>`.
- `CreateContainerConfigError` → a referenced ConfigMap or Secret does not exist.
- `ImagePullBackOff` → registry URL or credentials issue; cross-check with `CONTAINER_REGISTRY_URL` from `keos-runtime-info`.

---

### D7 — Downstream Blast Radius  *(Kustomization, HelmRelease, Sources)*

Find all resources that are currently blocked because they `dependsOn` the failing resource.

```bash
# Kustomizations that depend on the failing resource (cross-namespace search)
kubectl get kustomizations.kustomize.toolkit.fluxcd.io -A -o json | \
  jq -r --arg name "<name>" --arg ns "<ns>" \
  '.items[] |
   select(.spec.dependsOn != null) |
   select(any(.spec.dependsOn[];
     .name == $name and (.namespace == $ns or .namespace == null or .namespace == ""))) |
   [.metadata.namespace, .metadata.name,
    (.status.conditions[] | select(.type=="Ready") | .status + "/" + .reason + ": " + .message[:80])]
   | @tsv'

# HelmReleases in the same namespace (often co-blocked via a shared parent Kustomization)
kubectl get helmreleases.helm.toolkit.fluxcd.io -n <ns> --no-headers
```

**What to look for:**
- Resources with `DependencyNotReady` reason — they are directly blocked and will self-heal once the root cause is fixed.
- Resources with their own independent failures — do not conflate them with the cascade; list them separately.

---

### D8 — GitOps Repository Context  *(Kustomization, HelmRelease)*

Read the actual GitOps files to understand the **intended** configuration and compare it against what the live cluster shows.

```bash
# Step 1: get the overlay path and source repo from the Kustomization
kubectl get kustomization <name> -n <ns> \
  -o jsonpath='path={.spec.path} sourceRef={.spec.sourceRef.name}'

# Step 2: map the sourceRef name to the local git clone:
#   keos-apps            → /stratio/aws/flux/keos-apps
#   keos-system-services → /stratio/aws/flux/keos-system-services
#   keos-use-cases       → /stratio/aws/flux/keos-use-cases
#   keos-fleet           → /stratio/aws/flux/keos-fleet

# Step 3: read the overlay directory
#   <local-repo>/<spec.path>/kustomization.yaml
#   <local-repo>/<spec.path>/../base/sync.yaml  (for HelmRepository + HelmRelease)

# Step 4: for tenant-scoped components, derive the tenantName from the Kustomization name
# (pattern: <tenantName>-apps-<component> or <tenantName>-datastores-<component>)
# and read the tenant RSIP:
#   /stratio/aws/flux/keos-fleet/clusters/<cluster>/tenants/config/<tenantName>.yaml
# Focus on:
#   .spec.data.components.<componentType>[*].name          ← instance name
#   .spec.data.components.<componentType>[*].config.dependencies  ← declared deps
```

**What to look for:**
- An overlay path that does not exist in the git repo means the Kustomization is pointing to a non-existent path — `kustomize build` will fail.
- A component key or size in the RSIP that does not map to an overlay directory (e.g., `components/postgres/app/overlays/aws/XL` when only `S`, `M`, `L` exist).
- A `dependencies` block in the RSIP that references a component name that does not match the actual deployed component name — this causes wrong `dependsOn` substitution.

---

## Output Format

Produce the following report after all phases complete. Omit sections that are not applicable to the resource type.

```
## Deep Dive: <Kind>/<name> (<namespace>)

### Error  (full, untruncated)
Reason:           <reason from Ready condition>
Last transition:  <timestamp>
Message:
  <complete .status.conditions[Ready].message — no truncation>

### Source
  [OK/FAIL]  <SourceKind>/<source-name> (<source-ns>)
             ready=<True|False>  revision=<rev>  url=<url>

### Dependency Chain

  Upstream (what this depends on):
    [OK]     Kustomization/s000001-system-services (flux-system)  — Applied rev abc123
    [FAIL]   Kustomization/s000001-apps-postgres (flux-system)    — ReconciliationFailed  ← THIS

  Downstream (blocked by this failure):
    [BLOCKED]  Kustomization/s000001-apps-pgbouncer (s000001-datastores)  DependencyNotReady
    [BLOCKED]  Kustomization/s000001-apps-discovery (s000001-apps)        DependencyNotReady
    (none)  — if nothing depends on it

### Substitution Variables
  [OK]      ConfigMap/keos-runtime-info (flux-system)              keys: CLUSTER_NAME CLUSTER_DOMAIN ...
  [OK]      ConfigMap/s000001-runtime-info (s000001-system)        keys: TENANT_NAME ...
  [MISSING] Secret/s000001-runtime-secrets (s000001-system)        optional=false  ← NOT FOUND

### Namespace & Network
  Namespace <ns>: [OK]  phase=Active  capsule-tenant=s000001
  NetworkPolicies (2):
    s000001-datastores-ingress-egress  — egress: open / ingress: from [s000001-datastores, keos-datastores]
    postgres-pods-ingress              — ingress: from keos-core (app=sis)

### Pod State
  <pod-name>  CrashLoopBackOff  restarts=7
    Last log lines: <tail of logs>
    Mounted volumes missing: Secret/s000001-runtime-secrets

### GitOps Context
  Overlay path:   components/postgres/app/overlays/aws/S
  Repository:     keos-apps  →  /stratio/aws/flux/keos-apps
  Overlay file:   /stratio/aws/flux/keos-apps/components/postgres/app/overlays/aws/S/kustomization.yaml
  Tenant RSIP:    /stratio/aws/flux/keos-fleet/clusters/<cluster>/tenants/config/s000001.yaml
  Declared deps:  pgbackuprepository → pgbackuprepository
                  gosecAgentPostgres → psql-gosec-agent

### Root Cause

<One paragraph — synthesize all evidence above into a single, clear root-cause statement.
  Name the specific resource, field, or configuration that is wrong.
  Explain the causal chain: what is missing/wrong → what it prevents → what downstream effect that has.>

Example: "Secret `s000001-runtime-secrets` does not exist in namespace `s000001-system`.
This secret is declared as a non-optional entry in `spec.postBuild.substituteFrom` of
Kustomization `s000001-apps-postgres`. Without it, the kustomize-controller cannot complete
variable substitution and the Kustomization enters ReconciliationFailed. This blocks 2
downstream Kustomizations that list this Kustomization in their `dependsOn`."

### Blast Radius
  2 resources currently blocked:
    Kustomization/s000001-apps-pgbouncer  (s000001-datastores)  — DependencyNotReady
    Kustomization/s000001-apps-discovery  (s000001-apps)        — DependencyNotReady
```

---

## Operator Domain Extension

Run this section **after D1–D8** when a Stratio Operator Domain resource was detected.

### Step OD1 — Identify the Operator and Load its Tool-Skill

Load `diagnose-stratio-operators` from `/stratio/aws/flux/doctor-k8s/skills/diagnose-stratio-operators/SKILL.md` and run its detection commands. They return the operator type and the path to the matching tool-skill. Load that tool-skill as a command reference for the phases below.

### Step OD2 — Run Operator Health Phases (O1–O6)

Using commands from the tool-skill's **O1–O6** phases, run all six in parallel. Feed results back into the corresponding D-phases:

| Operator phase | Feeds into |
|---|---|
| **O1** — Operator Kustomization status | D3 (upstream dependency chain) |
| **O2** — Operator HelmRelease + helm history | D2 (source/revision) |
| **O3** — Operator pod health + logs | D6 (pod-level diagnostics) |
| **O4** — Prerequisites: Vault + secrets-operator | D3 (upstream dependencies — these always sit above the operator in the chain) |
| **O5** — CRD presence | Standalone — report missing CRDs as an independent finding |
| **O6** — ValidatingWebhook / MutatingWebhook | D1 (error extraction — webhook denials appear here) |

### Step OD3 — Run CR Health Phases (C1–C4)

When the failing resource is a CR (not the operator itself), run the tool-skill's **C1–C4** phases in parallel:

| CR phase | Feeds into |
|---|---|
| **C1** — CR `globalStatus` | D1 (full error — `globalStatus.status` is the CR-level health signal) |
| **C2** — CR Kustomization (`apps-{name}`) status + dependsOn + substituteFrom | D3 (upstream chain) + D4 (substitution variables) |
| **C3** — Namespace runtime-info, runtime-secrets, SecretsBundle, SecretsIdentities | D4 (substitution variables) |
| **C4** — Operator logs filtered to this CR name + CR events | D6 (pod-level logs) |

### Step OD4 — Run Component Deep-Dive Commands

Run the tool-skill's **component-specific deep-dive** commands (Patroni cluster state, Kafka broker/topic health, HDFS dfsadmin report, OpenSearch cluster health API). These are application-level signals that sit below the Kubernetes/Flux layer. Add findings to the D6 section of the report.

### Step OD5 — Apply Failure Patterns

After all phases complete, check the tool-skill's **Failure Patterns** section. Match the observed symptoms (error messages, missing CRDs, specific log lines, globalStatus codes) against the patterns table. Use the matching pattern to name and confirm the root cause in the report's "Root Cause" section.

### Operator Domain Output Additions

Add two sections to the standard report, between "Pod State" and "GitOps Context":

```
### Operator Health
  O1 Kustomization: [OK/FAIL]  system-services-<operator> (keos-datastores) — <status/reason>
  O2 HelmRelease:   [OK/FAIL]  <operator> — <reason>  (last helm history: <entry>)
  O3 Operator pods: [OK/FAIL]  <N> running  <log excerpt if failing>
  O4 Prerequisites: Vault=[OK/FAIL]  secrets-operator=[OK/FAIL]
  O5 CRDs:          [OK/MISSING]  <list each expected CRD>
  O6 Webhooks:      [OK/FAIL]     <webhook names present or absent>

### CR State  (CR-level failures only)
  globalStatus: <OK | NOK | WARNING | ERROR>
  <component health summary:>
    Patroni:   <patronictl list output summary — leader/replica state>
    — OR —
    OpenSearch: <cluster health: green/yellow/red — shard counts>
    — OR —
    Kafka:      <broker count, under-replicated partitions, controller>
    — OR —
    HDFS:       <safe mode status, live/dead datanodes, block health>
```

---

## System Services Extension

Run this section **after D1–D8** when a System Services Domain resource was detected.

### Step SS-A — Load the Tool-Skill

Load `diagnose-system-services` from `/stratio/aws/flux/doctor-k8s/skills/diagnose-system-services/SKILL.md` as the command reference for all phases below.

### Step SS-B — Run Phases in Parallel

Execute all applicable SS-phases simultaneously. Each phase's results feed directly into the corresponding D-phase in the report:

| SS phase | What it covers | Feeds into |
|---|---|---|
| **SS1** — Component Resolution | Kustomization name, overlay path, chart + version | D8 (GitOps context) |
| **SS2** — Flux layer (Kustomization + HelmRelease + helm history) | Full Flux reconciliation detail | D1 (error) + D2 (source) |
| **SS3** — Pod health + init containers + endpoints | Pod state, logs, vault-agent-init | D6 (pod-level) |
| **SS4** — Configuration & substitution | substituteFrom, valuesFrom, mounted volumes | D4 (substitution variables) |
| **SS5** — Dependency chain + foundational layer | dependsOn + cert-manager/vault/secrets-operator chain | D3 (upstream dependencies) |
| **SS6** — Networking | NetworkPolicies, cross-namespace egress, endpoints, ingress | D5 (namespace & network) |
| **SS7** — RBAC & permissions | ServiceAccount → Role/ClusterRole chain + can-i | New — always run for system services |
| **SS8** — Secret availability | Vault injection, SecretsBundle, replicator, cert-manager | D4 (substitution) + D6 (pod init) |

### Step SS-C — Apply Failure Patterns

After all phases complete, check the tool-skill's **Failure Patterns** table. Cross-reference observed symptoms against the table entries. Use the matching row to name and confirm the root cause in the report's "Root Cause" section.

### System Services Output Additions

Add two sections to the standard report, between "Pod State" and "GitOps Context":

```
### Foundational Layer
  cert-manager:          [OK/FAIL]  system-services-cert-manager (keos-core)
  vault:                 [OK/FAIL]  Vault pods N/N running  sealed=<true|false>
  vault-agent-injector:  [OK/FAIL]  system-services-vault-agent-injector (keos-core)
  secrets-operator:      [OK/FAIL]  system-services-secrets-operator (keos-core)
  kubernetes-replicator: [OK/FAIL]  system-services-kubernetes-replicator (keos-core)
  (omit entries that are [OK] when all are healthy — show [ALL OK] instead)

### Permissions & Network
  ServiceAccount: <sa-name>
  RBAC:    [OK/FAIL]  <binding-name> → <role-name>  <any missing permissions>
  NetPol:  [OK/FAIL]  <N> policies in <namespace>  <any blocked path noted>
  Secrets: [OK/FAIL]  keos-runtime-info=[OK/MISSING]  keos-runtime-secrets=[OK/MISSING]
                      vault-injected=[OK/DENIED/UNREACHABLE]  certs=[OK/PENDING]
```

---

## Cascading Failure Rule

If D3 (or SS-B phase SS5) reveals that this resource's failure is caused by an upstream failure (`DependencyNotReady` with the upstream dep also `Ready=False`), **pivot to the upstream resource** and run the full deep dive on that one first. Report the pivot clearly:

```
Upstream failure detected — redirecting deep dive to <Kind>/<name> (<namespace>).
```
