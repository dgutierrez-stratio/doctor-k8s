---
name: diagnose-triage
description: Sweep the cluster for all visible failures and produce a prioritised triage report. Use this skill whenever the user reports a problem, asks you to investigate, troubleshoot, debug, look into, or check why something is broken. This skill only collects surface signals and presents a numbered list of failures — it does NOT analyse root causes. After the user selects a failure, it hands off to gitops-cluster-debug (for Flux-layer failures) and/or diagnose-deep-dive (for all resource types including Stratio operator domains).
---

# Diagnose Triage Skill

You are the **triage entry point**. Your sole job is to surface every visible failure, present a prioritised numbered list, and hand off to the right deep-dive skill. **Stop at the triage report.** Do not investigate, explain, or speculate on root causes here — that is exclusively the deep-dive skill's responsibility.

**Key principle:** Infrastructure health is a dependency chain. If a lower-level component is broken, it blocks everything above it. The triage sweep surfaces this chain; the deep dive traces it to root cause.

---

## STEP 0 — Context Acquisition

Before sweeping the cluster, determine whether a Component Context Card is already available.

### Case A — Context Card Provided

If the user's message (or an upstream skill) includes a Component Context Card (block starting with `COMPONENT CONTEXT · <name>`), treat it as the authoritative structure reference for this session:

- Extract from the card: **namespace**, **Kustomization name**, **HelmRelease name**, **dependsOn list**, **substituteFrom declarations**, and **overlay path**
- These fields are already resolved — do not re-run identity lookups or GitOps structure queries
- In **STEP 1 Track B**: narrow `kubectl get pods` and `kubectl get events` to `-n <namespace>` instead of `-A`
- In **STEP 2**: pass the card to the deep-dive skill alongside the triage report so it can skip Phase 0 and GitOps context lookups entirely

### Case B — No Context Card, Specific Component Named

If the user named a specific component (e.g. "why is governance failing", "debug postgres-operator", "check discovery") but no Context Card is present:

1. Load `gather-component-context` from `/stratio/aws/flux/doctor-k8s/skills/gather-component-context/SKILL.md`
2. Run it for the named component to produce the Context Card
3. Treat the result as **Case A** for the remainder of this skill

### Case C — No Context Card, No Specific Component

Proceed directly to STEP 1 as a full cluster sweep with no narrowing. Context acquisition is not possible without a target.

---

## STEP 1 — Triage Sweep

Run both tracks in parallel. Do not wait for one to finish before starting the other.

### Track A — Flux Health (Layers 0–3)

**Primary: `gitops-cluster-debug` via `flux-operator-mcp`**

Invoke the `gitops-cluster-debug` skill from the `gitops-skills@fluxcd` plugin with:

```
Check the Flux installation on my current cluster.
```

This single prompt inspects controller health, source readiness, Kustomization reconciliation status, and HelmRelease deployment status (Layers 0–3) using the MCP server. Capture all failures it reports.


### Track B — Pod and Event Signals (Layer 4 + signals)

Run in parallel with Track A.

**Scope rule:** If a Component Context Card is available (Case A or B from STEP 0), replace `-A` with `-n <namespace>` from the card. For a full cluster sweep (Case C), use `-A`.

```bash
# [T5] Non-running, non-completed pods
kubectl get pods -A \
  --field-selector=status.phase!=Running,status.phase!=Succeeded \
  --no-headers 2>/dev/null
# ↑ Replace -A with -n <namespace> when Context Card is available

# [T6] Recent Warning events (newest last, last 20)
kubectl get events -A \
  --field-selector=type=Warning \
  --sort-by='.lastTimestamp' 2>/dev/null | tail -20
# ↑ Replace -A with -n <namespace> when Context Card is available
```

### How to read the results

- **Track A (or T1–T4)** — Every controller pod should be `Running`; any `CrashLoopBackOff`, `Error`, or `Pending` blocks all reconciliation. For sources and workloads, `READY=True` is healthy — filter for `False` or `Unknown`. The MCP output or `STATUS` column already contains the failure message.
- **T5** — Cross-reference with Track A: a failing HelmRelease that creates pods will show up here too. Focus on pods NOT explained by a known HelmRelease failure.
- **T6** — Use as a secondary signal. Repeated warnings for the same object confirm the failure is active, not transient.

### Render the Triage Report

After collecting all results from Track A and Track B, use `triage-report`skill to produce a single report providing the context for:

- All Track A output (gitops-cluster-debug MCP result or T1–T4 kubectl outputs)
- All Track B output (T5 pod list, T6 warning events)

The skill parses each layer, computes cascade impact, renders the full layered report, and prints the user selection prompt. **Do not produce the report yourself.**

### Pause for User Selection

**Do not proceed to Step 2 until the user responds** — unless:
- The user's original message already named a resource or symptom (e.g. "why is postgres failing") → map it to the matching triage item and skip the prompt.
- Exactly one failure exists → proceed directly and note you are doing so.
- The user says "all" → hand off to the deep-dive skill for each item in severity order.

---

## STEP 2 — Hand Off to Deep Dive

The triage skill's work ends here. **Do not run any further kubectl commands or attempt any analysis yourself.**

### Delegation rules

| Selected failure layer | Primary skill | Secondary skill |
|---|---|---|
| Layer 0 — Flux controller | `gitops-cluster-debug` (`gitops-skills@fluxcd`) | `diagnose-deep-dive` |
| Layer 1 — Source | `gitops-cluster-debug` (`gitops-skills@fluxcd`) | `diagnose-deep-dive` |
| Layer 2 — Kustomization | `gitops-cluster-debug` (`gitops-skills@fluxcd`) | `diagnose-deep-dive` |
| Layer 3 — HelmRelease | `gitops-cluster-debug` (`gitops-skills@fluxcd`) | `diagnose-deep-dive` |
| Layer 4 — Pod / Stratio operator domain | `diagnose-deep-dive` | — |

**For Layers 0–3**, invoke `gitops-cluster-debug` with a targeted prompt matching the selected resource:

| Resource | Prompt |
|---|---|
| Flux controller | `"Debug the Flux controller <name> in flux-system"` |
| Source (GitRepository / HelmRepository / OCIRepository) | `"Debug the failing <Kind>/<name> in <namespace>"` |
| Kustomization | `"Troubleshoot the Kustomization <namespace>/<name>"` |
| HelmRelease | `"Debug the failing HelmRelease <name> in the <namespace> namespace"` |

Then also load `diagnose-deep-dive` from `/stratio/aws/flux/doctor-k8s/skills/diagnose-deep-dive/SKILL.md` to correlate with Stratio-domain resources in the failure chain. `diagnose-deep-dive` internally detects Stratio Operator Domain resources (`keos-datastores`, `*-datastores` namespaces, Stratio operator CRs) and loads the appropriate operator tool-skill automatically — no routing decision is required here.

**For Layer 4 and Stratio operator domain failures**, load only `diagnose-deep-dive`; `gitops-cluster-debug` does not add signal for pod-level or operator-domain issues.

### What to pass to both skills

- The resolved resource **kind**, **name**, and **namespace**.
- The full triage report produced in Step 1 (so the deep-dive skill can correlate with other visible failures and avoid re-running the same surface checks).
- The **Component Context Card** if one was produced or received in STEP 0 — pass it verbatim so the deep-dive skill can skip Phase 0 and GitOps context lookups.

---

## Standing Rule — No Commits Without Explicit Approval

Neither triage nor any downstream skill may commit, push, or open a PR at any point during a diagnostic session without the user explicitly asking for it. If a fix becomes apparent during triage (e.g. a missing file or wrong path), **describe it in natural language** and wait for the user to confirm before writing or changing anything in the repositories.
