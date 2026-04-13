---
name: diagnose-deep-dive
description: Perform a deep-dive root-cause analysis on a specific failing resource identified by the triage sweep. Detects the resource domain (Stratio operator, system service, or Stratio application) in Phase 0 before running any commands, then routes to the appropriate tool-skill branch — eliminating command duplication. Produces a structured finding with a plain-language root cause and blast radius summary. Report format is homogeneous across all domains.
---

# Diagnose Deep-Dive Skill

## Entry Contract

**Input:** A resource identifier from the triage report — a number (`3`), a resource name (`HelmRelease/postgres-operator`), or a fully qualified form (`HelmRelease/postgres-operator (keos-datastores)`).

**First action:** Run **Phase 0** immediately to detect the domain and load the appropriate tool-skill. Do not run any kubectl commands before Phase 0 completes.

---

## Pre-Phase — Context Card Fast-Path

**Check first:** Has a Component Context Card been passed in (by `diagnose-triage` or directly by the user)?

A Context Card is present if the input contains a block starting with `COMPONENT CONTEXT · <name>`. When present:

| Normally resolved in | With Context Card |
|---|---|
| Phase 0 identity resolution (kind, name, namespace) | **Skip** — read from card Identity section |
| Phase 0 domain detection | **Skip** — derive from card Domain field |
| Phase 0 tool-skill load | **Load immediately** — domain is known |
| Branch C.4 / B.4 / D.5 GitOps Context commands | **Skip** — overlay path, source, and repo are in card GitOps Map |
| ValuesError substituteFrom lookup (C.2 / B.2 / D.2) | **Skip initial structure query** — substituteFrom declarations are in card Configuration section; only run existence checks (`kubectl get <kind> <name> -n <ns> --ignore-not-found`) for the specific non-optional entries the card lists |
| DependsOn chain navigation | **Accelerate** — declared dependencies are listed in card Flux Structure; jump directly to checking their Ready status |

When a Context Card is present, jump to **Phase 0 Step 3** (load the tool-skill) using the domain from the card, then proceed to Phase 1 execution branches directly. Do not re-run identity or structural lookups.

When a Context Card is **not** present, run Phase 0 in full as written below.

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
   | Everything else | **Stratio Application Domain** |

3. Load the tool-skill for the domain — **before running any diagnostic commands**:
   - **Operator Domain:** Load `diagnose-stratio-operators` from `/stratio/aws/flux/doctor-k8s/skills/diagnose-stratio-operators/SKILL.md`. Run its 4 detection commands to identify the specific operator type. Load the matching operator sub-skill as the command reference for Branch B.
   - **System Services Domain:** Load `diagnose-system-services` from `/stratio/aws/flux/doctor-k8s/skills/diagnose-system-services/SKILL.md`.
   - **Stratio Application Domain:** Load `diagnose-stratio-applications` from `/stratio/aws/flux/doctor-k8s/skills/diagnose-stratio-applications/SKILL.md`. It provides the full execution model (Steps D.1–D.5) and the chart config file reference.

4. Proceed to the matching execution branch below.

---

## Phase 1 — Execution Model

Three mutually exclusive branches. **Only one branch runs per deep-dive.** Each branch owns its blast-radius and GitOps context steps. **Stop and synthesize as soon as the root cause is clear — do not run further steps.**

**When the root cause requires a Flux YAML fix** (wrong apiVersion, missing field, substitution variable, chart reference): invoke the `gitops-knowledge` skill from `gitops-skills@fluxcd` to generate the corrected manifest. Do not hand-write Flux YAML — the skill reads OpenAPI schemas before generating and enforces correct `apiVersion`/`kind` pairs and field constraints for all Flux CRDs.

### Branch B — Operator Domain

Follow this decision tree exactly. **Run only the commands shown for the matching route. Stop and write the report as soon as root cause is identified.**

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

**If a Component Context Card is available:** file coordinates are already resolved in the card's GitOps Map section — skip this step and read paths directly from the card.

Otherwise: use the **Git Repository Paths** table from the loaded operator tool-skill. Read only the specific file that is relevant to the error.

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

Follow this decision tree exactly. **Run only the commands shown for the matching route. Stop and write the report as soon as root cause is identified.**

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

**If a Component Context Card is available:** overlay path, source repo, and file coordinates are already in the card's GitOps Map section — skip the kubectl lookup and read them from the card directly.

Otherwise:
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
| SS6 (if consulted for networking) | Permissions & Network |
| SS7 (if consulted for RBAC) | Permissions & Network |
| SS8 (if consulted for secrets) | Substitution Variables, Permissions & Network |

---

### Branch D — Stratio Application Domain

Follow the execution model from the loaded `diagnose-stratio-applications` tool-skill exactly (Steps D.1–D.5). **Run only the commands shown for the matching route. Stop and write the report as soon as root cause is identified.**

The tool-skill provides:
- **Step D.1** — Error Signal: 4 parallel commands (HelmRelease status, Kustomization status, pod states, MCP `gitops-cluster-debug`)
- **Step D.2** — Targeted Resolution: per-route commands for `DependencyNotReady`, `ChartFetchFailed`, `ValuesError`, `InstallFailed`/`UpgradeFailed`, pod-level failures
- **Step D.3** — Environment Configuration: live ConfigMap cross-reference against chart `config/<component>_env_vars.yaml` (run only when config is suspected)
- **Step D.4** — Blast Radius
- **Step D.5** — GitOps Context (skip unless path/overlay/substitute error)

**If a Component Context Card is available:** before running D.1, read the card's Configuration section for the declared `substituteFrom` entries and `substitute` variables. In D.2 `ValuesError` route, skip the initial substituteFrom structure query — use the card's declaration and run only existence checks for non-optional entries. In D.5, skip the spec.path/sourceRef kubectl lookup — use the GitOps Map from the card.

---

## Fix Proposal Protocol

**Never commit, push, or create a PR during a diagnostic session without explicit user confirmation.**

After identifying the root cause:

1. **Describe the fix in natural language first.** Explain what needs to change, in which file, and why — before touching anything.
2. **Ask for confirmation.** Use a clear question such as:
   > "I can apply this fix: [plain-language description of the change]. Shall I proceed?"
3. **Only act after the user explicitly approves.** Approval of one action (e.g. editing a file) does not imply approval of the next (e.g. committing, pushing, or opening a PR). Ask separately for each step.
4. **When in doubt, propose — don't act.** If the scope of the fix is ambiguous, describe the options and let the user choose.

This protocol applies at every stage: triage, deep-dive, GitOps YAML generation, and any interaction with the four repositories.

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

### Pod State
  <pod-name>  CrashLoopBackOff  restarts=7
    Last log lines: <tail of logs>
    Mounted volumes missing: Secret/s000001-runtime-secrets

### Application Health  (Stratio Application Domain only)
  HelmRelease: [OK/FAIL]  <app-name> (<ns>) — reason=<reason>  (helm history: <description>)
  Kustomization: [OK/FAIL]  apps-<app-name> (<ns>) — reason=<reason>
  Pods (<N> total):
    [Running]           <pod-name>
    [CrashLoopBackOff]  <pod-name>  restarts=<N>
      Last log lines: <tail excerpt>
  Postrequisites: [OK/FAIL/ABSENT]  apps-<app-name>-postrequisites (<ns>)

### Configuration  (Stratio Application Domain only)
  substituteFrom sources:
    [OK]      ConfigMap/keos-runtime-info (<ns>)         keys: CLUSTER_DOMAIN CONTAINER_REGISTRY_URL ...
    [OK]      ConfigMap/<tenant>-runtime-info (<ns>)      keys: TENANT_NAME PGCLUSTER_NAME ...
    [MISSING] Secret/<tenant>-runtime-secrets (<ns>)      optional=false  ← NOT FOUND
  substitute variables:
    PGBOUNCER_NAME=<value>   PGBOUNCER_NAMESPACE=<value>
    PGCLUSTER_NAME=<value>   PGCLUSTER_NAMESPACE=<value>
    [MISSING] VIRTUALIZER_NAME  ← referenced in values but absent from substitute block
  Live ConfigMap cross-reference (Step D.3 only):
    ConfigMap/<name> — key MB_DB_URL=<empty>  expected .Values.discovery.general.datastore.metadataDbIUrl
    Chart template: /stratio/aws/flux/charts/<app-name>/config/<component>_env_vars.yaml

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

If Step D.2-A (Stratio application), Step B.2 `DependencyNotReady` route (operator), or Step C.2 `DependencyNotReady` route (system services) reveals that this resource's failure is caused by an upstream failure (the listed dep also `Ready=False`), **pivot to the upstream resource** and run the full deep dive on that one first. Report the pivot clearly:

```
Upstream failure detected — redirecting deep dive to <Kind>/<name> (<namespace>).
```
