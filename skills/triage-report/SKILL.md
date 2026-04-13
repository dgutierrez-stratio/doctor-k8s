---
name: triage-report
description: Renders a structured, visually consistent triage report from raw cluster sweep data. Called by diagnose-triage after completing its sweep. Parses all six layers (L0–L4 + Signal), computes cascade impact, and produces a ranked Priority Summary. Never runs kubectl commands — it is a pure rendering step.
---

# Triage Report Skill

## Purpose and Input Contract

This skill **renders** a triage report. It is always called by `diagnose-triage` as its final step, after the sweep data has been collected. It never runs kubectl commands or calls MCP tools.

**Input** (passed by `diagnose-triage`):
- Track A output: gitops-cluster-debug MCP result, or raw kubectl T1–T4 outputs
- Track B output: T5 pod list, T6 warning events

**Output**: a single formatted report block followed by the user selection prompt.

---

## SECTION 1 — Parsing Rules per Layer

Parse the raw sweep data into a normalised structure for each layer before rendering. Every layer must produce at minimum: a status (`OK` or `FAILING`), a count line, and a list of items.

### Layer 0 — Flux Controllers

**Source:** gitops-cluster-debug output OR kubectl T1 (`kubectl get pods -n flux-system --no-headers`)

**Classify as FAILING** when any controller pod is:
- Not in `Running` phase, OR
- In `Running` phase but with restart count ≥ 10

**Severity:** `CRITICAL` (any controller down blocks all reconciliation cluster-wide)

**For each failing controller, extract:**

| Field | Source |
|---|---|
| `name` | Controller name (strip random pod suffix — use `source-controller`, `helm-controller`, etc.) |
| `namespace` | Always `flux-system` |
| `phase` | Pod phase or container state (`CrashLoopBackOff`, `Error`, `Pending`, `OOMKilled`, `ImagePullBackOff`) |
| `restarts` | Restart count if > 0 |
| `error` | Last termination reason if visible in T1 output |
| `duration` | Time since last restart or pod creation |

### Layer 1 — Sources

**Source:** gitops-cluster-debug output OR kubectl T2:
```bash
kubectl get gitrepositories,helmrepositories,ocirepositories -A --no-headers
```

**Classify as FAILING** when `READY=False` or `READY=Unknown`.

**Severity:** `ERROR` (a failed source blocks all Kustomizations and HelmReleases that depend on it)

**For each failing source, extract:**

| Field | Source |
|---|---|
| `kind` | `GitRepository`, `HelmRepository`, or `OCIRepository` |
| `name` and `namespace` | From output |
| `reason` | The `Ready=False` condition reason field |
| `message` | Condition message, truncated at 120 chars + `…` |
| `duration` | Elapsed since `.status.conditions[Ready].lastTransitionTime` |

### Layer 2 — Kustomizations

**Source:** gitops-cluster-debug output OR kubectl T3:
```bash
kubectl get kustomizations.kustomize.toolkit.fluxcd.io -A --no-headers
```

**Classify as FAILING** when `READY=False` or `READY=Unknown`.

**Severity:** `ERROR`

**For each failing Kustomization, extract:**

| Field | Source |
|---|---|
| `name` and `namespace` | From output |
| `reason` | `ReconciliationFailed`, `DependencyNotReady`, `BuildFailed`, etc. |
| `message` | Truncated at 120 chars + `…` |
| `duration` | Elapsed since `lastTransitionTime` |
| `cascade_from` | If reason is `DependencyNotReady`, parse the upstream resource name from the message |

### Layer 3 — HelmReleases

**Source:** gitops-cluster-debug output OR kubectl T4:
```bash
kubectl get helmreleases.helm.toolkit.fluxcd.io -A --no-headers
```

**Classify as FAILING** when `READY=False` or `READY=Unknown`.

**Severity:** `WARN` (failure is scoped to the HelmRelease's namespace)

**For each failing HelmRelease, extract:**

| Field | Source |
|---|---|
| `name` and `namespace` | From output |
| `reason` | `InstallFailed`, `UpgradeFailed`, `ChartFetchFailed`, etc. |
| `message` | Truncated at 120 chars + `…` |
| `duration` | Elapsed since `lastTransitionTime` |

### Layer 4 — Unhealthy Pods

**Source:** kubectl T5 (non-Running, non-Succeeded pods)

**Classify as FAILING** for every pod listed (T5 already filters to non-Running, non-Succeeded).

**Severity:** `WARN`

**For each failing pod, extract:**

| Field | Source |
|---|---|
| `name` and `namespace` | From output |
| `phase` | Pod phase or container state |
| `restarts` | Restart count |
| `caused_by` | If the pod's namespace matches a failing HelmRelease and labels include `app.kubernetes.io/instance` pointing to that HR — set `caused_by: WARN-N` |

### Signal — Recent Warning Events

**Source:** kubectl T6 (last 20 Warning events, sorted by timestamp)

**Aggregate** by `involvedObject.name`. For each unique object: count occurrences, capture the most recent `reason` and `message`.

**Surface only** objects that either:
- Already appear in a failing layer above, OR
- Have ≥ 3 Warning event occurrences

**For each event group, extract:**

| Field | Source |
|---|---|
| `object` | `Kind/name` |
| `namespace` | From event |
| `reason` | Event reason field |
| `count` | Number of Warning events for this object |
| `last_seen` | Most recent `lastTimestamp`, expressed as elapsed time |
| `cross_ref` | Triage number if the object appears in a layer above (e.g., `→ see WARN-4`) |

---

## SECTION 2 — Cascade Impact Rules

Compute cascade impact **after** parsing all layers, **before** rendering. This produces the `Impact` field shown on each failing item.

### Dependency chain

```
Layer 0: Flux Controllers
    ↓ (controls all reconciliation)
Layer 1: Sources
    ↓ (provides artifact to)
Layer 2: Kustomizations
    ↓ (manages HelmRelease objects)
Layer 3: HelmReleases
    ↓ (creates)
Layer 4: Pods
```

### Impact rules per layer

| Failing layer | Downstream impact to compute |
|---|---|
| L0 — any controller down | `blocks all reconciliation cluster-wide` — always use this label |
| L1 — source failing | From T3 output, find all Kustomizations whose `spec.sourceRef` matches this source. Count them and list their namespaces. Label: `blocks N kustomizations (<ns1>, <ns2>, …)` |
| L2 — kustomization failing | From other T3 entries, find Kustomizations with `DependencyNotReady` pointing to this one. From T4, find HelmReleases in the managed namespace. Label: `blocks N downstream kustomizations + N helmreleases` |
| L3 — HelmRelease failing | From T5, find pods in the same namespace with a matching `app.kubernetes.io/instance` label. Label: `N pods unhealthy in <namespace>` |
| L4 — pod, has `caused_by` | Do not compute separately. Cross-reference parent. |
| L4 — pod, no parent | `isolated pod failure` |

### Cascade annotation

- A Kustomization with `reason=DependencyNotReady` whose message references another failing Kustomization's name → mark `cascade_from` with the referenced resource
- A pod in the same namespace as a failing HelmRelease with matching `instance` label → set `caused_by: WARN-N`
- Multiple Kustomizations blocking on the same source → all trace back to that source as the root node

---

## SECTION 3 — Number Assignment

Assign sequential integers starting at `1` across all layers in order L0 → L1 → L2 → L3 → L4 → Signal.

- Numbers are assigned **only to failures**, not to `[OK]` states.
- The same number is used in the layer entry, in `Cascade` cross-references, and in the Priority Summary `#N` reference.
- `[OK]` states have no number suffix.

---

## SECTION 4 — Visual Report Template

Render the full report in this exact structure. All layers are always rendered, even when fully healthy.

### Status icons and severity badges

| Icon | Meaning |
|---|---|
| `✓` | Layer fully healthy — all resources OK |
| `✗` | CRITICAL or ERROR failure |
| `△` | WARN — localized, non-blocking failure |
| `●` | Signal — informational |

| Badge | When |
|---|---|
| `[CRITICAL-N]` | Layer 0 controller failure |
| `[ERROR-N]` | Layer 1 or Layer 2 failure |
| `[WARN-N]` | Layer 3 or Layer 4 failure |
| `[OK]` | Layer fully healthy — no number |

### Duration formatting

| Elapsed | Format |
|---|---|
| < 60 seconds | `< 1m` |
| 1–59 minutes | `Nm` (e.g., `23m`) |
| 1–23 hours | `Nh NNm` (e.g., `1h 12m`) |
| ≥ 24 hours | `Nd Nh` (e.g., `2d 3h`) |

### Message truncation

- Truncate error messages at 120 characters; append `…` (not `...`) when truncated.
- Never truncate resource names or namespace names.

### Full report structure

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  TRIAGE REPORT  ·  <cluster-name or "cluster">  ·  <timestamp UTC>
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

▶ [Layer 0]  Flux Controllers
─────────────────────────────────────────────────────────────────────
  ✓ [OK]  All 7 controllers Running

  ── when failing ──────────────────────────────────────────────────
  ✗ [CRITICAL-N]  <controller-name> (flux-system)
    Phase:    <phase>  (restarts: N)
    Since:    <duration>
    Error:    <termination reason or last log line, truncated at 120 chars>
    Impact:   ▶ blocks all reconciliation cluster-wide

▶ [Layer 1]  Sources  (<N failing / total>)
─────────────────────────────────────────────────────────────────────
  ✓ [OK]  All <N> sources ready

  ── when failing ──────────────────────────────────────────────────
  ✗ [ERROR-N]  <Kind>/<name> (<namespace>)
    Reason:   <condition reason>
    Since:    <duration>
    Error:    <message, truncated>
    Impact:   ▶ blocks <N> kustomizations (<ns1>, <ns2>, …)

▶ [Layer 2]  Kustomizations  (<N failing / total>)
─────────────────────────────────────────────────────────────────────
  ✓ [OK]  All <N> kustomizations reconciled

  ── when failing ──────────────────────────────────────────────────
  ✗ [ERROR-N]  Kustomization/<name> (<namespace>)
    Reason:   <condition reason>
    Since:    <duration>
    Error:    <message, truncated>
    Cascade:  └─ caused by ERROR-N above           ← only when cascade_from is set
    Impact:   ▶ blocks <N> downstream kustomizations + <N> helmreleases

▶ [Layer 3]  HelmReleases  (<N failing / total>)
─────────────────────────────────────────────────────────────────────
  ✓ [OK]  All <N> helmreleases deployed

  ── when failing ──────────────────────────────────────────────────
  △ [WARN-N]  HelmRelease/<name> (<namespace>)
    Reason:   <condition reason>
    Since:    <duration>
    Error:    <message, truncated>
    Impact:   ▶ <N> pods unhealthy in <namespace>

▶ [Layer 4]  Unhealthy Pods  (<N non-running>)
─────────────────────────────────────────────────────────────────────
  ✓ [OK]  All pods healthy

  ── when failing ──────────────────────────────────────────────────
  △ [WARN-N]  Pod/<name> (<namespace>)
    Phase:    <phase>  (restarts: N)
    Since:    <duration>
    Cascade:  └─ caused by WARN-N above            ← only when caused_by is set
    Impact:   ▶ isolated pod failure               ← only when no caused_by

▶ [Signal]  Recent Warning Events
─────────────────────────────────────────────────────────────────────
  ● [OK]  No warning events in last 20

  ── when events exist ─────────────────────────────────────────────
  ● Events aggregated by object (last 20 Warning events):

    <Kind>/<name>  (<namespace>)
      Reason: <reason>  ·  <N>×  ·  last: <elapsed>  →  see <BADGE-N>

    <Kind>/<name>  (<namespace>)
      Reason: <reason>  ·  <N>×  ·  last: <elapsed>              ← no cross-ref if not in a layer

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  PRIORITY SUMMARY  ·  <N> issues found  (<N> error chains, <N> isolated)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  #N  [ERROR]  <Kind>/<name> (<namespace>)
      Diagnosis:  <plain-English interpretation>
      Risk:       <downstream impact + duration>
      Hint:       <first thing to check or run>

  #N  [WARN]   <Kind>/<name> (<namespace>)
      Diagnosis:  <plain-English interpretation>
      Risk:       <downstream impact + duration>
      Hint:       <first thing to check or run>

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

---

## SECTION 5 — Priority Summary Rules

The Priority Summary is the actionable conclusion. It ranks only **root-cause nodes** — cascade children are folded into the root.

### What to include

- **Include:** the deepest-listed upstream root node in every cascade chain
- **Include:** any failing item with no upstream dependency (isolated failures)
- **Exclude:** any Kustomization with `reason=DependencyNotReady` whose upstream is also listed — it will self-heal when the root is fixed
- **Exclude:** any Pod with `caused_by` pointing to an already-listed HelmRelease

### Ranking order

1. Layer 0 failures always rank first, regardless of count
2. Within a layer, rank by duration (longest-failing first — indicates the problem is not transient)
3. Cascade chains count as a single entry ranked at the root node's layer and duration
4. Isolated WARNs rank last

### Per-item fields

| Field | Content |
|---|---|
| `#N` | The triage number of the root node for this chain |
| Severity badge | `[CRITICAL]`, `[ERROR]`, or `[WARN]` — no number suffix in the summary |
| Resource | `Kind/name (namespace)` |
| `Diagnosis` | One-line plain-English interpretation using the table below |
| `Risk` | Downstream impact — count of blocked/affected resources + duration failing |
| `Hint` | The first hypothesis to test or command to run |

### Diagnosis phrasing table

Match the failing item's error message against these patterns. Use the **first** matching row.

| Error pattern | Diagnosis |
|---|---|
| `authentication failed`, `401`, `403` | Authentication failure — credential expired, rotated, or missing |
| `no such host`, `connection refused`, `no route to host`, `dial tcp` | Source unreachable — network, DNS, or endpoint issue |
| `failed to fetch`, `timeout`, `context deadline exceeded` | Source fetch timeout — transient network or registry overload |
| `kustomize build failed`, `accumulating resources`, `missing file`, `evalsymlink` | Kustomize build error — file missing or path incorrect in Git repo |
| `DependencyNotReady` | Cascade — excluded from summary; counted in root node Risk |
| `already exists` (combined with `InstallFailed`) | Helm install blocked by pre-existing resource — state divergence |
| `immutable field` (combined with `UpgradeFailed`) | Helm upgrade blocked by immutable field — resource recreation required |
| `rendered manifests` (combined with `InstallFailed`) | Helm template error — chart values or CRDs misconfigured |
| `ChartFetchFailed` | Chart source unreachable — HelmRepository down or chart version missing |
| `CrashLoopBackOff` | Pod restart loop — application failing to start; check logs |
| `OOMKilled` | Container exceeded memory limit — OOM kill |
| `ImagePullBackOff`, `ErrImagePull` | Image not pullable — registry unreachable or credentials missing |
| `FailedScheduling`, `Unschedulable` | Pod unschedulable — resource pressure, taints, or node selectors mismatch |
| *(no match)* | `<reason>` — review full error message for details |

### Summary header

- When failures exist: `N issues found (N error chains, N isolated)`
  - "error chain" = a root node that has at least one cascade child
  - "isolated" = a leaf-node failure with no cascade children and no `caused_by`
- When no failures: `No failures detected — cluster healthy`

---

## SECTION 6 — Healthy Cluster Example

When the cluster is fully healthy, still render the complete report:

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  TRIAGE REPORT  ·  eosdev  ·  2026-04-10 09:14 UTC
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

▶ [Layer 0]  Flux Controllers
─────────────────────────────────────────────────────────────────────
  ✓ [OK]  All 7 controllers Running

▶ [Layer 1]  Sources  (0 failing / 11 total)
─────────────────────────────────────────────────────────────────────
  ✓ [OK]  All 11 sources ready

▶ [Layer 2]  Kustomizations  (0 failing / 28 total)
─────────────────────────────────────────────────────────────────────
  ✓ [OK]  All 28 kustomizations reconciled

▶ [Layer 3]  HelmReleases  (0 failing / 34 total)
─────────────────────────────────────────────────────────────────────
  ✓ [OK]  All 34 helmreleases deployed

▶ [Layer 4]  Unhealthy Pods  (0 non-running)
─────────────────────────────────────────────────────────────────────
  ✓ [OK]  All pods healthy

▶ [Signal]  Recent Warning Events
─────────────────────────────────────────────────────────────────────
  ● [OK]  No warning events in last 20

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  PRIORITY SUMMARY  ·  No failures detected — cluster healthy
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Which issue should I investigate?
Enter a number (e.g. 3), a resource name (e.g. HelmRelease/postgres-operator), "all", or "none" if cluster is healthy.
```

---

## SECTION 7 — Multi-Failure Worked Example

### Scenario

A cluster with 5 distinct problems spanning 3 cascade chains:

- **L0:** All 7 controllers Running → OK
- **L1:** `GitRepository/keos-apps` (flux-system) — READY=False, reason=Failed, message: `failed to checkout: authentication failed for 'https://git.int.stratio.com/keos-apps'`, 1h 12m ago
- **L1:** `HelmRepository/stratio-charts` (flux-system) — READY=False, reason=Failed, message: `failed to fetch chart index: Get "https://qa.int.stratio.com/repository/helm/index.yaml": dial tcp: no route to host`, 23m ago
- **L2:** `Kustomization/s000001-apps` (flux-system) — DependencyNotReady, message: `dependency 'flux-system/keos-apps' is not ready`, 1h 12m ago → cascade from GitRepository/keos-apps
- **L2:** `Kustomization/s000001-system-services` (flux-system) — ReconciliationFailed, message: `kustomize build failed: accumulating resources: missing file kustomization.yaml: evalsymlink failure on path`, 47m ago (independent)
- **L2:** `Kustomization/s000001-apps-discovery` (s000001-apps) — DependencyNotReady, message: `dependency 'flux-system/s000001-apps' is not ready`, 1h 12m ago → cascade from s000001-apps
- **L3:** `HelmRelease/postgres-operator` (keos-datastores) — InstallFailed, message: `rendered manifests contain a resource that already exists: PermissionBinding.authorization.k8s.io "postgres-operator-controller-manager" already exists`, 3h 05m ago (independent)
- **L4:** `Pod/postgres-operator-7d9f4c-xkp2r` (keos-datastores) — CrashLoopBackOff, 22 restarts, caused_by WARN-7 (postgres-operator HR)
- **L4:** `Pod/discovery-6c8b9d-r7lmn` (s000001-apps) — CrashLoopBackOff, 9 restarts (no parent HR in failing list)
- **Signal T6:** InstallFailed on HelmRelease/postgres-operator 14×; BackOff on both pods

### Number assignment

| # | Resource | Layer | Note |
|---|---|---|---|
| 1 | GitRepository/keos-apps | L1 | Root of ERROR-1→ERROR-3→ERROR-5 chain |
| 2 | HelmRepository/stratio-charts | L1 | Independent root |
| 3 | Kustomization/s000001-apps | L2 | Cascade from ERROR-1 |
| 4 | Kustomization/s000001-system-services | L2 | Independent root |
| 5 | Kustomization/s000001-apps-discovery | L2 | Cascade from ERROR-3 (chain: 1→3→5) |
| 6 | HelmRelease/postgres-operator | L3 | Independent root |
| 7 | Pod/postgres-operator-7d9f4c-xkp2r | L4 | caused_by WARN-6 |
| 8 | Pod/discovery-6c8b9d-r7lmn | L4 | Isolated |

### Cascade computation

- **ERROR-1** (GitRepository/keos-apps): blocks Kustomizations in s000001-apps, s000001-datastores, stratio-apps (3 total)
- **ERROR-2** (HelmRepository/stratio-charts): blocks HelmReleases across keos-datastores, keos-observability, keos-auth (7 total, if detectable from T4)
- **ERROR-3** (Kustomization/s000001-apps): cascade from ERROR-1; blocks 1 downstream kustomization (ERROR-5)
- **ERROR-4** (Kustomization/s000001-system-services): blocks 2 downstream kustomizations + 4 HelmReleases
- **ERROR-5** (Kustomization/s000001-apps-discovery): cascade from ERROR-3; leaf node (0 additional)
- **WARN-6** (HelmRelease/postgres-operator): 3 pods unhealthy in keos-datastores
- **WARN-7** (Pod/postgres-operator-7d9f4c-xkp2r): caused_by WARN-6
- **WARN-8** (Pod/discovery-6c8b9d-r7lmn): isolated

### Priority Summary exclusions

- **ERROR-3** excluded (DependencyNotReady; upstream ERROR-1 is listed)
- **ERROR-5** excluded (DependencyNotReady; upstream ERROR-3 is listed — full chain: 1→3→5)
- **WARN-7** excluded (caused_by WARN-6)

### Rendered report

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  TRIAGE REPORT  ·  eosdev  ·  2026-04-10 11:42 UTC
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

▶ [Layer 0]  Flux Controllers
─────────────────────────────────────────────────────────────────────
  ✓ [OK]  All 7 controllers Running

▶ [Layer 1]  Sources  (2 failing / 11 total)
─────────────────────────────────────────────────────────────────────
  ✗ [ERROR-1]  GitRepository/keos-apps (flux-system)
    Reason:   Failed
    Since:    1h 12m
    Error:    failed to checkout: authentication failed for 'https://git.int.stratio.com/keos-apps'
    Impact:   ▶ blocks 3 kustomizations (s000001-apps, s000001-datastores, stratio-apps)

  ✗ [ERROR-2]  HelmRepository/stratio-charts (flux-system)
    Reason:   Failed
    Since:    23m
    Error:    failed to fetch chart index: Get "https://qa.int.stratio.com/repository/helm/index.y…
    Impact:   ▶ blocks 7 helmreleases across keos-datastores, keos-observability, keos-auth

▶ [Layer 2]  Kustomizations  (3 failing / 28 total)
─────────────────────────────────────────────────────────────────────
  ✗ [ERROR-3]  Kustomization/s000001-apps (flux-system)
    Reason:   DependencyNotReady
    Since:    1h 12m
    Error:    dependency 'flux-system/keos-apps' is not ready
    Cascade:  └─ caused by ERROR-1 above
    Impact:   ▶ blocks 1 downstream kustomization

  ✗ [ERROR-4]  Kustomization/s000001-system-services (flux-system)
    Reason:   ReconciliationFailed
    Since:    47m
    Error:    kustomize build failed: accumulating resources: missing file kustomization.yaml: eval…
    Impact:   ▶ blocks 2 downstream kustomizations + 4 helmreleases

  ✗ [ERROR-5]  Kustomization/s000001-apps-discovery (s000001-apps)
    Reason:   DependencyNotReady
    Since:    1h 12m
    Error:    dependency 'flux-system/s000001-apps' is not ready
    Cascade:  └─ caused by ERROR-3 (chain: ERROR-1 → ERROR-3 → ERROR-5)
    Impact:   ▶ 0 additional (leaf node)

▶ [Layer 3]  HelmReleases  (1 failing / 34 total)
─────────────────────────────────────────────────────────────────────
  △ [WARN-6]  HelmRelease/postgres-operator (keos-datastores)
    Reason:   InstallFailed
    Since:    3h 05m
    Error:    rendered manifests contain a resource that already exists: PermissionBinding.authori…
    Impact:   ▶ 3 pods unhealthy in keos-datastores

▶ [Layer 4]  Unhealthy Pods  (2 non-running)
─────────────────────────────────────────────────────────────────────
  △ [WARN-7]  Pod/postgres-operator-7d9f4c-xkp2r (keos-datastores)
    Phase:    CrashLoopBackOff  (restarts: 22)
    Since:    3h 01m
    Cascade:  └─ caused by WARN-6 above

  △ [WARN-8]  Pod/discovery-6c8b9d-r7lmn (s000001-apps)
    Phase:    CrashLoopBackOff  (restarts: 9)
    Since:    28m
    Impact:   ▶ isolated pod failure

▶ [Signal]  Recent Warning Events
─────────────────────────────────────────────────────────────────────
  ● Events aggregated by object (last 20 Warning events):

    HelmRelease/postgres-operator  (keos-datastores)
      Reason: InstallFailed  ·  14×  ·  last: 4m ago  →  see WARN-6

    Pod/postgres-operator-7d9f4c-xkp2r  (keos-datastores)
      Reason: BackOff  ·  22×  ·  last: 1m ago  →  see WARN-7

    Pod/discovery-6c8b9d-r7lmn  (s000001-apps)
      Reason: BackOff  ·  9×  ·  last: 3m ago  →  see WARN-8

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  PRIORITY SUMMARY  ·  8 issues found  (3 error chains, 2 isolated)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  #1  [ERROR]  GitRepository/keos-apps (flux-system)
      Diagnosis:  Authentication failure — deploy key expired, rotated, or missing
      Risk:       3 kustomizations blocked in cascade (ERROR-1 → ERROR-3 → ERROR-5), 1h 12m
      Hint:       Check spec.secretRef on GitRepository; verify deploy key in git provider

  #2  [ERROR]  HelmRepository/stratio-charts (flux-system)
      Diagnosis:  Source unreachable — network, DNS, or endpoint issue
      Risk:       7 helmreleases cannot install/upgrade across 3 namespaces, 23m
      Hint:       Check network route to qa.int.stratio.com:11443; verify HelmRepository URL

  #4  [ERROR]  Kustomization/s000001-system-services (flux-system)
      Diagnosis:  Kustomize build error — file missing or path incorrect in Git repo
      Risk:       2 kustomizations + 4 helmreleases blocked, 47m
      Hint:       Check spec.path overlay in keos-system-services; verify kustomization.yaml exists

  #6  [WARN]   HelmRelease/postgres-operator (keos-datastores)
      Diagnosis:  Helm install blocked by pre-existing PermissionBinding — state divergence
      Risk:       3 pods CrashLoopBackOff in keos-datastores, 3h 05m and growing
      Hint:       Delete conflicting PermissionBinding or suspend+resume the HelmRelease

  #8  [WARN]   Pod/discovery-6c8b9d-r7lmn (s000001-apps)
      Diagnosis:  Pod restart loop — application failing to start; check logs
      Risk:       Isolated pod failure in s000001-apps, 28m
      Hint:       kubectl logs discovery-6c8b9d-r7lmn -n s000001-apps --previous

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Which issue should I investigate?
Enter a number (e.g. 1), a resource name (e.g. GitRepository/keos-apps), or "all".
```
