---
name: diagnose-stratio-applications
description: Command reference and execution model for diagnosing Stratio business applications (discovery, genai, governance, intelligence, virtualizer, rocket, connectors, etc.) running in tenant app namespaces (*-apps, *-genai, *-rocket, *-intelligence). Used by diagnose-deep-dive when the failing resource lives in a tenant application namespace. Covers HelmRelease/Kustomization Flux failures, pod-level diagnostics, environment configuration cross-referencing (live ConfigMaps vs chart env_var templates), dependency chain to datastores operators, and post-requisite Job failures. Does not produce a report — that is diagnose-deep-dive's job.
---

# Stratio Applications — Tool Library

> **Reference library and execution model consulted by `diagnose-deep-dive` for the Stratio Application Domain.** `diagnose-deep-dive` loads this skill when the failing resource lives in a tenant application namespace (`*-apps`, `*-genai`, `*-rocket`, `*-intelligence`). Follow the Steps D.1–D.5 execution model. **Cherry-pick commands for the matching error route — do not run all steps by default.**

---

## Naming Conventions

| Entity | Pattern | Example |
|---|---|---|
| App Kustomization | `apps-<component-name>` in `<tenant>-apps` | `apps-discovery` in `s000001-apps` |
| HelmRelease | `<app-name>` = `spec.releaseName` | `discovery` |
| HelmRepository | `helm-universe` in app namespace | `helm-universe` in `s000001-apps` |
| Postrequisite Kustomization | `apps-<component-name>-postrequisites` | `apps-discovery-postrequisites` |
| Tenant namespaces | `*-apps`, `*-genai`, `*-rocket`, `*-intelligence` | `s000001-apps`, `s000001-genai` |
| Chart local path | `/stratio/aws/flux/charts/<app-name>/` | `/stratio/aws/flux/charts/discovery/` |
| Chart config files | `charts/<app-name>/config/<component>_env_vars.yaml` | `charts/discovery/config/discovery_env_vars.yaml` |

---

## Step D.1 — Error Signal (always first, 4 commands in parallel)

```bash
kubectl get helmrelease <app-name> -n <ns> \
  -o jsonpath='hr_reason={.status.conditions[?(@.type=="Ready")].reason}{"\n"}hr_msg={.status.conditions[?(@.type=="Ready")].message}'

kubectl get kustomization apps-<app-name> -n <ns> \
  -o jsonpath='ks_reason={.status.conditions[?(@.type=="Ready")].reason}{"\n"}ks_msg={.status.conditions[?(@.type=="Ready")].message}'

kubectl get pods -n <ns> -l app.kubernetes.io/instance=<app-name> --no-headers 2>/dev/null

# MCP — targeted HelmRelease debug (run in parallel with the kubectl commands above)
gitops-cluster-debug (gitops-skills@fluxcd):
  "Debug the failing HelmRelease <app-name> in the <ns> namespace"
```

**Read all four signals. Go to the matching route in Step D.2. Run no other commands until D.2 is complete.**

Routing table:

```
ks_reason=DependencyNotReady                    → D.2-A
hr_reason=ChartFetchFailed                      → D.2-B
hr_reason=ValuesError or ks substituteFrom msg  → D.2-C
hr_reason=InstallFailed or UpgradeFailed        → D.2-D
Pods failing (CrashLoop/Init/Pending/Pull)      → D.2-E  → D.3 if config suspected
No clear signal                                 → D.2-F
```

---

## Step D.2 — Targeted Resolution (1–3 commands per route)

---

**D.2-A — `ks_reason=DependencyNotReady`** — extract dep name+namespace from `ks_msg`:

```bash
kubectl get kustomization <dep-name> -n <dep-ns> \
  -o jsonpath='ready={.status.conditions[?(@.type=="Ready")].status} reason={.status.conditions[?(@.type=="Ready")].reason}{"\n"}msg={.status.conditions[?(@.type=="Ready")].message}'
```

→ Dep `ready=False` → **Cascading Failure Rule: pivot deep dive to the upstream resource. STOP.**

If dep name is not clear from `ks_msg`, list the full `dependsOn`:

```bash
kubectl get kustomization apps-<app-name> -n <ns> \
  -o jsonpath='{range .spec.dependsOn[*]}{.namespace}{"\t"}{.name}{"\n"}{end}'
```

---

**D.2-B — `hr_reason=ChartFetchFailed`** — the `helm-universe` HelmRepository cannot fetch the chart:

```bash
kubectl get helmrepository helm-universe -n <ns> \
  -o jsonpath='ready={.status.conditions[?(@.type=="Ready")].status} url={.spec.url}{"\n"}msg={.status.conditions[?(@.type=="Ready")].message}'
```

If `ready=False` → check the cluster-level copy:

```bash
kubectl get helmrepository helm-universe -n flux-system \
  -o jsonpath='ready={.status.conditions[?(@.type=="Ready")].status} url={.spec.url}'
```

---

**D.2-C — `hr_reason=ValuesError` or `ks_msg` references a missing `substituteFrom` entry** — one or more substitution sources is missing or has an incorrect key:

```bash
kubectl get kustomization apps-<app-name> -n <ns> \
  -o jsonpath='{range .spec.postBuild.substituteFrom[*]}{.kind}/{.name} optional={.optional}{"\n"}{end}'
```

For each non-optional entry: `kubectl get <kind> <name> -n <ns> --ignore-not-found -o name`

If all `substituteFrom` entries exist, check the explicit `substitute` block for missing variable names:

```bash
kubectl get kustomization apps-<app-name> -n <ns> \
  -o jsonpath='{.spec.postBuild.substitute}'
```

Cross-check the variable names against what the HelmRelease `values:` block references (e.g. `${PGBOUNCER_NAME}`, `${OSCLUSTER_NAME}`). A missing key causes `ValuesError` with a message naming the unresolved `${VAR}` token.

**Common required `substitute` keys per app:**

| App | Required keys |
|---|---|
| `discovery` | `PGBOUNCER_NAME`, `PGBOUNCER_NAMESPACE`, `PGCLUSTER_NAME`, `PGCLUSTER_NAMESPACE` |
| `governance`, `intelligence` | `PGBOUNCER_NAME`, `PGBOUNCER_NAMESPACE`, `PGCLUSTER_NAME`, `PGCLUSTER_NAMESPACE` |
| `virtualizer` | postgres keys + `CONNECTORS_NAME`, `CONNECTORS_NAMESPACE` |
| `genai` | postgres keys + `OSCLUSTER_NAME`, `OSCLUSTER_NAMESPACE`, `VIRTUALIZER_NAME`, `VIRTUALIZER_NAMESPACE`, `DISCOVERY_NAME`, `DISCOVERY_NAMESPACE` |
| `rocket` | postgres + virtualizer + connectors + `GENAI_NAME`, `GENAI_NAMESPACE` |
| `connectors`, `bdl-datarest`, `dlc-entity` | `PGBOUNCER_NAME`, `PGBOUNCER_NAMESPACE`, `PGCLUSTER_NAME`, `PGCLUSTER_NAMESPACE` |

---

**D.2-D — `hr_reason=InstallFailed` or `hr_reason=UpgradeFailed`** — Helm rendering or deployment failed:

```bash
helm history <app-name> -n <ns> --max 3
helm get values <app-name> -n <ns> 2>/dev/null
```

Read the `DESCRIPTION` column of the most recent failed release in `helm history` — it contains the full Helm error string. If the error mentions a missing or wrong value key → proceed to **Step D.3** to cross-reference the chart config.

---

**D.2-E — Kustomization READY but pods failing (CrashLoopBackOff / Init:Error / Pending / ImagePullBackOff)**

```bash
kubectl logs <first-failing-pod> -n <ns> --tail=80 2>/dev/null
```

Supplement only if those logs are empty or inconclusive:

- `CrashLoopBackOff` → `kubectl logs <pod> -n <ns> --previous --tail=80`
- `Init:Error` → `kubectl logs <pod> -n <ns> -c vault-agent-init --tail=30`
- `Pending` → `kubectl describe pod <pod> -n <ns>` (read Events section only)
- `ImagePullBackOff` → `kubectl describe pod <pod> -n <ns>` (read image name and registry from Events; cross-check `CONTAINER_REGISTRY_URL` from `keos-runtime-info`)

**If a postrequisite Job is failing** (Kustomization name ends in `-postrequisites`):

```bash
kubectl get pods -n <ns> -l job-name=<job-name> --no-headers
kubectl logs -n <ns> -l job-name=<job-name> --tail=80 2>/dev/null
```

If logs mention a missing env var, bad config value, or connection refused to a dependency service → proceed to **Step D.3**.

---

**D.2-F — No clear signal** — surface hidden conditions:

```bash
kubectl describe helmrelease <app-name> -n <ns>
```

If still unclear: `helm history <app-name> -n <ns> --max 3`

---

## Step D.3 — Environment Configuration (run only when pod failure or config issue suspected; skip otherwise)

The authoritative env vars that pods are actually running with live in ConfigMaps in the tenant namespace. Cross-reference these against the chart's template mappings to find misconfigured keys.

**Get live ConfigMaps for the app (run in parallel):**

```bash
kubectl get configmap -n <ns> -l app.kubernetes.io/instance=<app-name> \
  -o jsonpath='{range .items[*]}{.metadata.name}{"\n"}{range $k,$v := .data}{"\t"}{$k}={$v}{"\n"}{end}{end}'

kubectl get configmap -n <ns> -l app.kubernetes.io/name=<component-name> \
  -o jsonpath='{range .items[*]}{.metadata.name}{"\n"}{range $k,$v := .data}{"\t"}{$k}={$v}{"\n"}{end}{end}'
```

**Cross-reference with the chart config template:**

Read the local chart file at `/stratio/aws/flux/charts/<chart-name>/config/<component>_env_vars.yaml`. Each line maps a Helm values path (`.Values.<path>`) to a container env key name. If a live ConfigMap has an empty or wrong value for a key, trace back to the corresponding `.Values.<path>` entry in the HelmRelease `values:` block to find the misconfigured source.

For **multi-component apps**, read only the config file that matches the failing pod's component — use the pod label `app.kubernetes.io/component` to identify it:

| App | Config files |
|---|---|
| `discovery` | `config/discovery_env_vars.yaml` |
| `genai` | `config/genai_api_env_vars.yaml`, `config/genai_gateway_env_vars.yaml`, `config/genai_ui_env_vars.yaml`, `config/genai_developer_proxy_env_vars.yaml` |
| `governance` | `config/businessglossary_api_env_vars.yaml`, `config/datamarket_api_env_vars.yaml`, `config/discovery_manager_env_vars.yaml`, `config/governance_ui_env_vars.yaml`, `config/governance_datamarket_ui_env_vars.yaml`, `config/ontology_graph_api_env_vars.yaml`, `config/scheduler_agent_env_vars.yaml` |

If the env var file does not exist for an app, the app does not use ConfigMap-mounted env vars — check pod spec `env:` blocks via `kubectl get pod <pod> -n <ns> -o jsonpath='{range .spec.containers[*]}{.name}{": "}{range .env[*]}{.name}={.value}{" "}{end}{"\n"}{end}'` instead.

---

## Step D.4 — Blast Radius (skip if dependents are already visible from triage context)

```bash
kubectl get kustomizations.kustomize.toolkit.fluxcd.io -A \
  -o jsonpath='{range .items[*]}{.metadata.namespace}{"\t"}{.metadata.name}{"\t"}{.status.conditions[?(@.type=="Ready")].reason}{"\n"}{end}' \
  | grep DependencyNotReady
```

Filter for entries whose message references `<app-name>`. Resources with `DependencyNotReady` will self-heal when the root cause is fixed.

---

## Step D.5 — GitOps Context (skip unless error involves a path, overlay, or missing substitute variable)

```bash
kubectl get kustomization apps-<app-name> -n <ns> \
  -o jsonpath='path={.spec.path} source={.spec.sourceRef.name} substituteFrom={range .spec.postBuild.substituteFrom[*]}{.kind}/{.name}{" "}{end}'
```

Map `source` → local repo: `keos-apps` → `/stratio/aws/flux/keos-apps`

Read **only** the specific file at `spec.path` that is relevant to the error. Do not read multiple files speculatively.

**Overlay path patterns for Stratio apps:**

| Pattern | Description |
|---|---|
| `components/<app>/app/overlays/<size>` | Main HelmRelease overlay (S / M / L) |
| `components/<app>/app/overlays/<type>/<size>` | Typed overlays (e.g. `s3/M`, `hdfs/L` for spark-history, rocket) |
| `components/<app>/config/<feature>/postrequisites` | Post-install Job overlay |

---

## Report Section Mapping

| Data source | Report section in diagnose-deep-dive output |
|---|---|
| D.1 HelmRelease `hr_reason` + `hr_msg` | Error, Application Health |
| D.1 Kustomization `ks_reason` + `ks_msg` | Error, Dependency Chain |
| D.1 pod summary | Application Health |
| D.1 MCP gitops-cluster-debug output | Error, Source, GitOps Context |
| D.2-A dep check | Dependency Chain (Cascading Failure pivot) |
| D.2-B HelmRepository status | Source |
| D.2-C `substituteFrom` + `substitute` check | Configuration |
| D.2-D helm history + helm get values | Error, Configuration |
| D.2-E pod logs | Application Health |
| D.2-E postrequisite Job logs | Application Health |
| D.3 live ConfigMaps | Configuration |
| D.3 chart env_vars file | Configuration |
| D.4 blast radius grep | Blast Radius |
| D.5 overlay path + source | GitOps Context |
