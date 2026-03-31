---
name: diagnose-triage
description: Sweep the cluster for all visible failures and produce a prioritised triage report. Use this skill whenever the user reports a problem, asks you to investigate, troubleshoot, debug, look into, or check why something is broken. This skill only collects surface signals and presents a numbered list of failures — it does NOT analyse root causes. After the user selects a failure, it always hands off to diagnose-deep-dive, which internally handles all resource types including Stratio operator domain resources.
---

# Diagnose Triage Skill

You are the **triage entry point**. Your sole job is to surface every visible failure, present a prioritised numbered list, and hand off to the right deep-dive skill. **Stop at the triage report.** Do not investigate, explain, or speculate on root causes here — that is exclusively the deep-dive skill's responsibility.

**Key principle:** Infrastructure health is a dependency chain. If a lower-level component is broken, it blocks everything above it. The triage sweep surfaces this chain; the deep dive traces it to root cause.

---

## STEP 1 — Quick Triage Sweep

**Run ALL of the following commands in a single parallel batch.** Do not wait for one to finish before starting another.

```bash
# [T1] Flux controller pods — detect crashed or missing controllers
kubectl get pods -n flux-system --no-headers

# [T2] All Flux sources — GitRepository, HelmRepository, OCIRepository
kubectl get gitrepositories,helmrepositories,ocirepositories \
  -A 2>/dev/null

# [T3] All Kustomizations — reconciliation status + message
kubectl get kustomizations.kustomize.toolkit.fluxcd.io \
  -A 2>/dev/null

# [T4] All HelmReleases — install/upgrade status + message
kubectl get helmreleases.helm.toolkit.fluxcd.io \
  -A 2>/dev/null

# [T5] Non-running, non-completed pods (all namespaces)
kubectl get pods -A \
  --field-selector=status.phase!=Running,status.phase!=Succeeded \
  --no-headers 2>/dev/null

# [T6] Recent Warning events (newest last, last 20)
kubectl get events -A \
  --field-selector=type=Warning \
  --sort-by='.lastTimestamp' 2>/dev/null | tail -20
```

### How to read the results

- **T1** — Every pod should be `Running`. Any `CrashLoopBackOff`, `Error`, or `Pending` means a controller is down and blocks all reconciliation.
- **T2–T4** — `READY=True` is healthy. Filter for `False` or `Unknown`. The `STATUS` column already contains the failure message.
- **T5** — Cross-reference with T3/T4: a failing HelmRelease that creates pods will show up here too. Focus on pods NOT explained by a known HelmRelease failure.
- **T6** — Use as a secondary signal. Repeated warnings for the same object confirm the failure is active, not transient.

### Triage Report Format

After collecting all results, produce a **Triage Report** ordered by severity (critical → error → warn):

```
## Triage Report

### [Layer 0] Flux Controllers
  [OK] All controllers Running
  — OR —
  [CRITICAL-1] source-controller (flux-system) — CrashLoopBackOff

### [Layer 1] Sources  (N failing / total)
  [OK] All sources ready
  — OR —
  [ERROR-2] GitRepository/keos-apps (flux-system) — failed to checkout: authentication failed

### [Layer 2] Kustomizations  (N failing / total)
  [OK] All reconciled
  — OR —
  [ERROR-3] Kustomization/s000001-system-services (flux-system)
            ReconciliationFailed: kustomize build failed: accumulating resources: ...

### [Layer 3] HelmReleases  (N failing / total)
  [OK] All deployed
  — OR —
  [WARN-4] HelmRelease/postgres-operator (keos-datastores)
           InstallFailed: rendered manifests contain a resource that already exists

### [Layer 4] Unhealthy Pods  (N non-running)
  [OK] All pods healthy
  — OR —
  [WARN-5] Pod/discovery-7d9f4c-xkp2r (s000001-apps) — CrashLoopBackOff

### [Signal] Recent Warning Events
  [OK] No recent warnings
  — OR —
  Top repeated warnings (object → reason → count):
    HelmRelease/postgres-operator → InstallFailed → 8x
    Pod/discovery-7d9f4c-xkp2r → BackOff → 23x
```

**Severity and label rules:**

| Label | When to use |
|---|---|
| `[CRITICAL-N]` | Flux controller is down — blocks all reconciliation |
| `[ERROR-N]` | Source or Kustomization not ready — blocks downstream HelmReleases |
| `[WARN-N]` | HelmRelease failed or pod unhealthy — localized blast radius |

- Every failure gets a sequential number `N` (used for user selection in the next step).
- Healthy layers show `[OK]` with no number.
- Truncate long messages at ~120 chars and append `…` — the deep dive will fetch the full message.
- If a pod failure is clearly caused by an already-listed HelmRelease failure, note it inline rather than listing it separately: `(caused by WARN-4 above)`.

### Pause for User Selection

After the Triage Report, print exactly this prompt:

```
Which issue should I investigate?
Enter a number (e.g. 3), a resource name (e.g. HelmRelease/postgres-operator), or "all".
```

**Do not proceed to Step 2 until the user responds** — unless:
- The user's original message already named a resource or symptom (e.g. "why is postgres failing") → map it to the matching triage item and skip the prompt.
- Exactly one failure exists → proceed directly and note you are doing so.
- The user says "all" → hand off to the deep-dive skill for each item in severity order.

---

## STEP 2 — Hand Off to Deep Dive

The triage skill's work ends here. **Do not run any further kubectl commands or attempt any analysis yourself.** Load the appropriate deep-dive skill and pass it the selected resource.

### Delegation rules

Load `diagnose-deep-dive` from `/stratio/aws/flux/doctor-k8s/skills/diagnose-deep-dive/SKILL.md` for **every** selected resource, regardless of namespace or resource type. `diagnose-deep-dive` internally detects Stratio Operator Domain resources and loads the appropriate operator tool-skill as needed — no routing decision is required here.

### What to pass to the deep-dive skill

- The resolved resource **kind**, **name**, and **namespace**.
- The full triage report produced in Step 1 (so the deep-dive skill can correlate with other visible failures and avoid re-running the same surface checks).
