---
name: diagnose-deep-dive
description: Perform a deep-dive root-cause analysis on a specific failing resource identified by the triage sweep. Detects the resource domain (generic, Stratio operator, or system service) in Phase 0 before running any commands, then routes to the appropriate tool-skill branch — eliminating command duplication. Produces a structured finding with a plain-language root cause and blast radius summary. Report format is homogeneous across all domains.
---

# Diagnose Deep-Dive Skill

## Entry Contract

**Input:** A resource identifier from the triage report — a number (`3`), a resource name (`HelmRelease/postgres-operator`), or a fully qualified form (`HelmRelease/postgres-operator (keos-datastores)`).

**First action:** Run **Phase 0** immediately to detect the domain and load the appropriate tool-skill. Do not run any kubectl commands before Phase 0 completes.

---

## Phase 0 — Domain Detection & Tool Loading

*Run first, before any kubectl commands.*

1. Resolve the resource **kind**, **name**, and **namespace** from the triage context. If a triage number was given, map it to the corresponding resource.

2. Determine the domain — check in this order:

   | Condition | Domain |
   |---|---|
   | Namespace is `keos-datastores` or matches `*-datastores` | **Operator Domain** |
   | Resource kind/name matches a Stratio operator (`postgres-operator`, `opensearch-operator`, `kafka-operator`, `hdfs-operator`) or CR (`PgCluster`, `PgBouncer`, `PgBackupRepository`, `PgBackup`, `OsCluster`, `Kafka`, `HdfsCluster`, …) | **Operator Domain** |
   | Namespace matches `keos-*` (any `keos-` prefix except `keos-datastores`) | **System Services Domain** |
   | Kustomization `spec.path` contains `keos-system-services` | **System Services Domain** |
   | Everything else | **Generic Domain** |

3. Load the tool-skill for the domain — **before running any diagnostic commands**:
   - **Operator Domain:** Load `diagnose-stratio-operators` from `/stratio/aws/flux/doctor-k8s/skills/diagnose-stratio-operators/SKILL.md`. Run its 4 detection commands to identify the specific operator type. Load the matching operator sub-skill as the command reference for Branch B.
   - **System Services Domain:** Load `diagnose-system-services` from `/stratio/aws/flux/doctor-k8s/skills/diagnose-system-services/SKILL.md`.
   - **Generic Domain:** No tool-skill needed.

4. Proceed to the matching execution branch below.

---

## Execution Model

Three mutually exclusive branches. **Only one branch runs per deep-dive.** D7 and D8 always run at the end regardless of branch. **Stop and synthesize as soon as the root cause is clear — do not run further phases.**

### Branch A — Generic Domain

Run D1 first (always). After D1, route to only the phases that match the error signal — do not run all phases by default.

```
D1 (error extraction — always)
    ↓
Route from D1 error:
  DependencyNotReady               → D3 only → D7+D8
  Source issue (ChartFetchFailed)  → D2 only → D7+D8
  ValuesError / substitution error → D4 only → D7+D8
  Pod-level failure                → D6 → (D5 only if network suspected) → D7+D8
  Source resource type             → D4 (auth secret) → D7+D8
  No clear signal                  → D2 → D3 → D4 → D7+D8
```

**D5 (networking) and D6 (pods): run only when pod-level or connectivity symptoms are present.** Do not run as a default step.

For Sources (`GitRepository`, `HelmRepository`, `OCIRepository`): D1 → D4 (auth secret) → D7
For a `Pod`: D1 → D6 → D5 (network if suspected) → D3 (owner chain if needed)

### Branch B — Operator Domain

**D1-D6 are NOT run.** Follow this decision tree exactly. **Run only the commands shown for the matching route. Stop and write the report as soon as root cause is identified.**

#### Step B.1 — Error Signal (always, 4 commands in parallel)

```bash
kubectl get kustomization system-services-<operator> -n keos-datastores \
  -o jsonpath='ks_reason={.status.conditions[?(@.type=="Ready")].reason}{"\n"}ks_msg={.status.conditions[?(@.type=="Ready")].message}'

kubectl get pods -n keos-datastores -l app.kubernetes.io/name=<operator> --no-headers

kubectl get <kind> <name> -n <tenant>-datastores \
  -o jsonpath='globalStatus={.status.globalStatus.status}'

kubectl get kustomization apps-<cr-name> -n <tenant>-datastores \
  -o jsonpath='cr_reason={.status.conditions[?(@.type=="Ready")].reason}{"\n"}cr_msg={.status.conditions[?(@.type=="Ready")].message}'
```

**Read the signals. Go to the matching route in Step B.2. Run no other commands until B.2 is complete.**

#### Step B.2 — Targeted Resolution (1-3 commands per route)

---

**`ks_reason=DependencyNotReady`**
```bash
kubectl get pods -n keos-vault --no-headers
kubectl get pods -n keos-core -l app.kubernetes.io/name=secrets-operator --no-headers
```
If Vault or secrets-operator not Running → **Cascading Failure Rule. STOP.**

---

**Operator ks NotReady, other reason**
```bash
kubectl describe helmrelease <operator> -n keos-datastores
```

---

**Operator pods not Running**
```bash
kubectl logs -n keos-datastores -l app.kubernetes.io/name=<operator> --tail=100
```

---

**`globalStatus=NOK` or `globalStatus=ERROR`** — follow `cr_reason`:
- `DependencyNotReady` → `kubectl get kustomization <dep-from-msg> -n <dep-ns> --no-headers` → Cascading Failure Rule if dep NotReady
- `ValuesError` / substituteFrom issue:
  ```bash
  kubectl get kustomization apps-<cr-name> -n <tenant>-datastores \
    -o jsonpath='{range .spec.postBuild.substituteFrom[*]}{.kind}/{.name} optional={.optional}{"\n"}{end}'
  ```
  For each non-optional: `kubectl get <kind> <name> -n <tenant>-datastores --ignore-not-found -o name`
- No clear ks error → operator logs for this CR:
  ```bash
  kubectl logs -n keos-datastores -l app.kubernetes.io/name=<operator> --tail=200 | grep -i "<cr-name>"
  ```

---

**CR OK but component degraded** — run the single health-status command from the tool-skill deep-dive section (Patroni `patronictl list`, OpenSearch `_cluster/health`, Kafka `--describe --under-replicated-partitions`, HDFS `dfsadmin -report`). Run 1 command; escalate only if output is ambiguous.

---

#### Step B.3 — Blast Radius (skip if dependents are already visible from triage context)

```bash
kubectl get kustomizations.kustomize.toolkit.fluxcd.io -A \
  -o jsonpath='{range .items[*]}{.metadata.namespace}{"\t"}{.metadata.name}{"\t"}{.status.conditions[?(@.type=="Ready")].reason}{"\n"}{end}' \
  | grep DependencyNotReady
```

#### Step B.4 — GitOps Context (skip unless error involves a path, overlay, or RSIP issue)

Use the **Git Repository Paths** table from the loaded operator tool-skill. Read only the specific file that is relevant to the error.

| Data source | Report section |
|---|---|
| B.1 operator ks status | Error, Operator Health, Dependency Chain |
| B.1 operator pod state | Pod State, Operator Health |
| B.1 CR globalStatus | Error |
| B.1 CR ks status | Dependency Chain, Substitution Variables |
| Step B.2 operator logs | Pod State, Operator Health |
| Step B.2 CR ks detail | Dependency Chain, Substitution Variables |
| Component deep-dive (if run) | CR State |

---

### Branch C — System Services Domain

**D1-D6 are NOT run.** Follow this decision tree exactly. **Run only the commands shown for the matching route. Stop and write the report as soon as root cause is identified.**

#### Step C.1 — Error Signal (always, 2 commands in parallel)

```bash
kubectl get kustomization system-services-<name> -n <ns> \
  -o jsonpath='reason={.status.conditions[?(@.type=="Ready")].reason}{"\n"}msg={.status.conditions[?(@.type=="Ready")].message}'

kubectl get pods -n <ns> -l app.kubernetes.io/name=<name> --no-headers 2>/dev/null
```

**Read `reason` and pod states. Go directly to the matching route in Step C.2. Run no other commands until C.2 is complete.**

#### Step C.2 — Targeted Resolution (1-2 commands per route)

---

**`reason=DependencyNotReady`** — extract dep name+namespace from `msg`:
```bash
kubectl get kustomization <dep-name> -n <dep-ns> --no-headers
```
→ Dep `READY=False` → **Cascading Failure Rule: run Step C.1 on the dep. STOP.**

---

**`reason=ChartFetchFailed`**
```bash
kubectl get helmrelease <name> -n <ns> \
  -o jsonpath='source={.spec.chart.spec.sourceRef.kind}/{.spec.chart.spec.sourceRef.name}'
```
Then: `kubectl get <sourceKind> <sourceName> -n flux-system --no-headers`

---

**`reason=InstallFailed` or `reason=UpgradeFailed`**
```bash
helm history <name> -n <ns> --max 3
```

---

**`reason=ValuesError` or missing substituteFrom entry**
```bash
kubectl get kustomization system-services-<name> -n <ns> \
  -o jsonpath='{range .spec.postBuild.substituteFrom[*]}{.kind}/{.name} optional={.optional}{"\n"}{end}'
```
For each non-optional: `kubectl get <kind> <name> -n <ns> --ignore-not-found -o name`

---

**Kustomization READY, pods failing (CrashLoopBackOff / Init:Error / Pending)**
```bash
kubectl logs <first-failing-pod> -n <ns> --tail=50 2>/dev/null
```
Supplement only if those logs are empty or inconclusive:
- `CrashLoopBackOff` → `kubectl logs <pod> -n <ns> --previous --tail=50`
- `Init:Error` → `kubectl logs <pod> -n <ns> -c vault-agent-init --tail=30`
- `Pending` → `kubectl describe pod <pod> -n <ns>` (read Events section only)

---

**No clear signal** → `kubectl describe kustomization system-services-<name> -n <ns>` — read `status.conditions` block. If still unclear: `helm history <name> -n <ns> --max 3`.

For edge cases (networking / RBAC / secrets) consult the specific commands in the tool-skill — do not run entire SS phases. Pick the 1-2 commands that test the specific hypothesis.

---

#### Step C.3 — Blast Radius (skip if dependents are already visible from triage context)

```bash
kubectl get kustomizations.kustomize.toolkit.fluxcd.io -A \
  -o jsonpath='{range .items[*]}{.metadata.namespace}{"\t"}{.metadata.name}{"\t"}{.status.conditions[?(@.type=="Ready")].reason}{"\n"}{end}' \
  | grep DependencyNotReady
```

#### Step C.4 — GitOps Context (skip unless error involves a path, overlay, or RSIP issue)

```bash
kubectl get kustomization system-services-<name> -n <ns> \
  -o jsonpath='path={.spec.path} source={.spec.sourceRef.name}'
```
Map `source` → local repo (`keos-system-services` → `/stratio/aws/flux/keos-system-services`). Read only the file at `spec.path`.

| Data source | Report section |
|---|---|
| C.1 ks status + reason | Error, Source |
| C.1 pod summary | Pod State (summary) |
| C.2 dep check | Dependency Chain |
| C.2 helm history | Source, Error |
| C.2 substituteFrom check | Substitution Variables |
| C.2 pod logs | Pod State |
| SS5 (if consulted for foundational) | Foundational Layer, Dependency Chain |
| SS6 (if consulted for networking) | Namespace & Network |
| SS7 (if consulted for RBAC) | Permissions & Network |
| SS8 (if consulted for secrets) | Substitution Variables, Permissions & Network |

---

## Branch A — Generic Diagnostic Phases

### D1 — Full Error Extraction  *(Generic only — run first)*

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
- For Kustomizations: `ReconciliationFailed` reason contains the exact kustomize or substitution error.
- For HelmReleases: `InstallFailed` / `UpgradeFailed` reasons include the Helm error string.
- Events show *repeated* failures with timestamps — helps distinguish transient from persistent issues.

---

### D2 — Source & Revision Check  *(Generic only)*

Verify the upstream source is healthy and at the expected revision.

```bash
# --- Kustomization: check its GitRepository ---
kubectl get kustomization <name> -n <ns> \
  -o jsonpath='{.spec.sourceRef.kind}{"\t"}{.spec.sourceRef.name}{"\t"}{.spec.sourceRef.namespace}'

kubectl get gitrepository <source-name> -n <source-ns:-flux-system> \
  -o jsonpath='ready={.status.conditions[?(@.type=="Ready")].status} revision={.status.artifact.revision} url={.spec.url}'

# --- HelmRelease: check its HelmRepository and chart spec ---
kubectl get helmrelease <name> -n <ns> \
  -o jsonpath='sourceRef={.spec.chart.spec.sourceRef.kind}/{.spec.chart.spec.sourceRef.name} chart={.spec.chart.spec.chart} version={.spec.chart.spec.version}'

kubectl get helmrepository <repo-name> -n <repo-ns> \
  -o jsonpath='ready={.status.conditions[?(@.type=="Ready")].status} url={.spec.url}'
```

**What to look for:**
- `ready=False` on the source means the resource cannot fetch new content regardless of its own config.
- A `revision` mismatch between the source and the Kustomization's `status.lastAppliedRevision` means reconciliation is stuck on an old revision.
- For HelmReleases, if chart `version` is a wildcard and the HelmRepository is unreachable, the controller cannot resolve the chart.

---

### D3 — Dependency Chain Upward  *(Generic only)*

Trace what this resource depends on and surface any upstream failures.

```bash
# --- Kustomization: list dependsOn and check each ---
kubectl get kustomization <name> -n <ns> \
  -o jsonpath='{range .spec.dependsOn[*]}{.namespace}{"\t"}{.name}{"\n"}{end}'

# For each listed dependency — check Ready condition:
kubectl get kustomization <dep-name> -n <dep-ns> \
  -o jsonpath='{.metadata.namespace}/{.metadata.name}{"\t"}{.status.conditions[?(@.type=="Ready")].status}{"\t"}{.status.conditions[?(@.type=="Ready")].reason}{"\t"}{.status.conditions[?(@.type=="Ready")].message}'

# --- HelmRelease: find the parent Kustomization ---
kubectl get kustomizations.kustomize.toolkit.fluxcd.io -A \
  -o jsonpath='{range .items[*]}{.metadata.namespace}{"\t"}{.metadata.name}{"\t"}{.spec.path}{"\n"}{end}' \
  | grep <component-keyword>
```

**What to look for:**
- If any upstream Kustomization has `Ready=False`, the root cause lives higher up — trace it first.
- `DependencyNotReady` reason: the failure is in the listed dependency, not in this resource's own manifests.
- Cross-namespace `dependsOn` are common: a Kustomization in `s000001-datastores` may depend on one in `flux-system`.

---

### D4 — Substitution Variables / Auth Secret / Helm Values  *(Generic only)*

**For Kustomizations** — verify all `postBuild.substituteFrom` entries exist:

```bash
kubectl get kustomization <name> -n <ns> \
  -o jsonpath='{range .spec.postBuild.substituteFrom[*]}{.kind}{"\t"}{.name}{"\t"}optional={.optional}{"\n"}{end}'

kubectl get configmap <cm-name> -n <target-ns> --ignore-not-found \
  -o jsonpath='EXISTS keys={range $k,$v := .data}{$k}{" "}{end}'

kubectl get secret <secret-name> -n <target-ns> --ignore-not-found \
  -o jsonpath='EXISTS keys={range $k,$v := .data}{$k}{" "}{end}'

kubectl get kustomization <name> -n <ns> \
  -o jsonpath='{.spec.postBuild.substitute}'
```

**For Sources** — check the referenced auth Secret:

```bash
kubectl get <gitrepository|helmrepository|ocirepository> <name> -n <ns> \
  -o jsonpath='secretRef={.spec.secretRef.name}'

kubectl get secret <secret-name> -n <ns> --ignore-not-found \
  -o jsonpath='EXISTS type={.type} keys={range $k,$v := .data}{$k}{" "}{end}'
```

**For HelmReleases** — inspect effective values and release history:

```bash
helm get values <release-name> -n <ns> 2>/dev/null
helm history <release-name> -n <ns> --max 5 2>/dev/null

kubectl get helmrelease <name> -n <ns> \
  -o jsonpath='{range .spec.valuesFrom[*]}{.kind}/{.name} optional={.optional}{"\n"}{end}'
```

**What to look for:**
- A **missing** non-optional ConfigMap or Secret in `substituteFrom` is one of the most common Kustomization failure causes.
- A **missing auth Secret** for a GitRepository causes authentication failures that look like network errors.
- For HelmReleases, `valuesFrom` references to missing ConfigMaps/Secrets cause `InstallFailed` with a message about missing values.

---

### D5 — Namespace & Network Check  *(Generic only)*

```bash
kubectl get namespace <ns> \
  -o jsonpath='name={.metadata.name} phase={.status.phase} capsule-tenant={.metadata.labels.capsule\.clastix\.io/tenant}'

kubectl get networkpolicies -n <ns> \
  -o custom-columns="NAME:.metadata.name,POD-SELECTOR:.spec.podSelector,POLICY-TYPES:.spec.policyTypes"

kubectl get networkpolicies -n <ns> -o yaml | grep -A 20 "ingress:"

kubectl get networkpolicies -n <dep-ns> -o wide
```

**What to look for:**
- A namespace that does not exist means the Kustomization that creates it has not reconciled yet.
- Missing `capsule.clastix.io/tenant` label means the namespace is not enrolled — Capsule may be blocking resource creation.
- A NetworkPolicy that blocks ingress from the pod's calling namespace causes connection errors that surface as application-level failures.

---

### D6 — Pod-Level Diagnostics  *(Generic only)*

```bash
kubectl get pods -n <ns> -l app.kubernetes.io/instance=<release-name> --no-headers 2>/dev/null
kubectl get pods -n <ns> --no-headers  # fallback: all pods in namespace

# For each non-Running pod — run in parallel:
kubectl describe pod <pod-name> -n <ns>
kubectl logs <pod-name> -n <ns> --tail=100 2>/dev/null
kubectl logs <pod-name> -n <ns> --previous --tail=50 2>/dev/null

kubectl get pod <pod-name> -n <ns> \
  -o jsonpath='{range .spec.volumes[*]}vol={.name} cm={.configMap.name} secret={.secret.secretName}{"\n"}{end}'
```

**What to look for:**
- `CrashLoopBackOff` → check `--previous` logs for the exit error.
- `Pending` → check `describe` for `FailedScheduling` events (resource pressure, node selectors, taints).
- `Init:Error` / `Init:CrashLoopBackOff` → init container failure; check `kubectl logs <pod> -c <init-container-name>`.
- `CreateContainerConfigError` → a referenced ConfigMap or Secret does not exist.
- `ImagePullBackOff` → registry URL or credentials issue; cross-check `CONTAINER_REGISTRY_URL` from `keos-runtime-info`.

---

## Universal Phases

### D7 — Downstream Blast Radius  *(run for Branch A; for B/C use Steps B.3/C.3)*

Skip if the triage report already shows which resources are blocked.

```bash
kubectl get kustomizations.kustomize.toolkit.fluxcd.io -A \
  -o jsonpath='{range .items[*]}{.metadata.namespace}{"\t"}{.metadata.name}{"\t"}{.status.conditions[?(@.type=="Ready")].reason}{"\n"}{end}' \
  | grep DependencyNotReady
```

Filter the output for entries whose message references `<name>`. Resources with `DependencyNotReady` will self-heal when the root cause is fixed.

---

### D8 — GitOps Repository Context  *(optional — skip unless root cause involves a path, overlay, or RSIP issue)*

**Do not run D8 by default.** Run only when: the error message references a specific path, an overlay does not exist, or the root cause is ambiguous after all other steps.

```bash
# Get the overlay path (1 command)
kubectl get kustomization <name> -n <ns> \
  -o jsonpath='path={.spec.path} sourceRef={.spec.sourceRef.name}'
```

Map `sourceRef` → local repo:
- `keos-apps` → `/stratio/aws/flux/keos-apps`
- `keos-system-services` → `/stratio/aws/flux/keos-system-services`
- `keos-use-cases` → `/stratio/aws/flux/keos-use-cases`
- `keos-fleet` → `/stratio/aws/flux/keos-fleet`

Read **only** the specific file at `spec.path` that is relevant to the error (e.g., kustomization.yaml at the overlay path). Do not read multiple files speculatively.

---

## Output Format

Produce the following report after all phases complete. **Omit sections not applicable to the resource type or domain.** Always include Error, Root Cause, and Blast Radius.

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

### Operator Health  (Operator Domain only)
  O1 Kustomization: [OK/FAIL]  system-services-<operator> (keos-datastores) — <status/reason>
  O2 HelmRelease:   [OK/FAIL]  <operator> — <reason>  (last helm history: <entry>)
  O3 Operator pods: [OK/FAIL]  <N> running  <log excerpt if failing>
  O4 Prerequisites: Vault=[OK/FAIL]  secrets-operator=[OK/FAIL]
  O5 CRDs:          [OK/MISSING]  <list each expected CRD>
  O6 Webhooks:      [OK/FAIL]     <webhook names present or absent>

### CR State  (Operator Domain — CR failures only)
  globalStatus: <OK | NOK | WARNING | ERROR>
  <component health summary:>
    Patroni:    <patronictl list output summary — leader/replica state>
    OpenSearch: <cluster health: green/yellow/red — shard counts>
    Kafka:      <broker count, under-replicated partitions, controller>
    HDFS:       <safe mode status, live/dead datanodes, block health>

### Foundational Layer  (System Services Domain only)
  cert-manager:          [OK/FAIL]  system-services-cert-manager (keos-core)
  vault:                 [OK/FAIL]  Vault pods N/N running  sealed=<true|false>
  vault-agent-injector:  [OK/FAIL]  system-services-vault-agent-injector (keos-core)
  secrets-operator:      [OK/FAIL]  system-services-secrets-operator (keos-core)
  kubernetes-replicator: [OK/FAIL]  system-services-kubernetes-replicator (keos-core)
  (show [ALL OK] when none are failing)

### Permissions & Network  (System Services Domain only)
  ServiceAccount: <sa-name>
  RBAC:    [OK/FAIL]  <binding-name> → <role-name>  <any missing permissions>
  NetPol:  [OK/FAIL]  <N> policies in <namespace>  <any blocked path noted>
  Secrets: [OK/FAIL]  keos-runtime-info=[OK/MISSING]  keos-runtime-secrets=[OK/MISSING]
                      vault-injected=[OK/DENIED/UNREACHABLE]  certs=[OK/PENDING]

### GitOps Context
  Overlay path:   <spec.path value>
  Repository:     <sourceRef name>  →  <local path>
  Overlay file:   <full path to kustomization.yaml>
  Tenant RSIP:    <path if tenant-scoped>
  Declared deps:  <RSIP component dependencies if present>

### Root Cause

<One paragraph — synthesize all evidence above into a single, clear root-cause statement.
  Name the specific resource, field, or configuration that is wrong.
  Explain the causal chain: what is missing/wrong → what it prevents → what downstream effect that has.>

### Blast Radius
  <N> resources currently blocked:
    <Kind>/<name>  (<namespace>)  — <reason>
```

---

## Cascading Failure Rule

If D3 (generic) or O1/O4 (operator) or SS5 (system services) reveals that this resource's failure is caused by an upstream failure (`DependencyNotReady` with the upstream dep also `Ready=False`), **pivot to the upstream resource** and run the full deep dive on that one first. Report the pivot clearly:

```
Upstream failure detected — redirecting deep dive to <Kind>/<name> (<namespace>).
```
