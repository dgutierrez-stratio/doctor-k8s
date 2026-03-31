---
name: diagnose-system-services
description: Command reference library for diagnosing any keos-system-services component. Used by diagnose-deep-dive when the failing resource lives in a keos-* namespace (keos-core, keos-vault, keos-observability, keos-auth, keos-idp, keos-ingress, keos-security, keos-storage, keos-ops, keos-networking — but NOT keos-datastores which is handled by the operator domain). Provides component resolution, Flux layer check, pod diagnostics, configuration/substitution check, dependency chain analysis, networking inspection, RBAC audit, secret availability check, failure patterns lookup, namespace reference, and git paths. Does not produce a report — that is diagnose-deep-dive's job.
---

# System Services — Tool Library

> **Command reference used by `diagnose-deep-dive`.** Run only the phases requested. Do not produce a report or analysis from this file.

---

## Component Namespace Reference

Use this table to locate a failing component when only its name is known.

| Namespace | Components (typical) |
|---|---|
| `keos-core` | `cert-manager`, `trust-manager`, `kyverno`, `secrets-operator`, `vault-agent-injector`, `kubernetes-replicator`, `node-operator`, `gosec-operator` |
| `keos-vault` | `vault`, `vault-operator`, `etcd-vault` |
| `keos-observability` | `prometheus`, `prometheus-operator`, `grafana`, `loki`, `fluentd`, `alertmanager`, `thanos`, `pushgateway`, `kube-state-metrics`, `blackbox-exporter`, `prometheus-adapter`, `certificates-exporter` |
| `keos-auth` | `sis`, `sis-api`, `oauth2-proxy`, `ldap-query-exporter` |
| `keos-idp` | `idp`, `idp-operator` |
| `keos-ingress` | `ingress-nginx` |
| `keos-networking` | `k8s-gateway`, `external-dns`, `metallb`, `tigera-operator` |
| `keos-security` | `clamav` |
| `keos-storage` | `aws-efs-csi-driver`, `local-path-provisioner`, `nfs-subdir-external-provisioner` |
| `keos-ops` | `metrics-server`, `vpa`, `tenant-operator` |
| `keos-datastores` | **Operator domain — use `diagnose-stratio-operators` instead** |

---

## Phase SS1 — Component Resolution

Identify the component's full Flux context. Run in parallel:

```bash
# Find the Kustomization managing this component
# Convention: Kustomization name = "system-services-<component-name>" in the component namespace
kubectl get kustomization system-services-<component-name> -n <namespace> \
  -o jsonpath='ready={.status.conditions[?(@.type=="Ready")].status} reason={.status.conditions[?(@.type=="Ready")].reason} path={.spec.path} source={.spec.sourceRef.name}{"\n"}message={.status.conditions[?(@.type=="Ready")].message}'

# Find the HelmRelease
kubectl get helmrelease <component-name> -n <namespace> \
  -o jsonpath='ready={.status.conditions[?(@.type=="Ready")].status} reason={.status.conditions[?(@.type=="Ready")].reason} chart={.spec.chart.spec.chart} version={.spec.chart.spec.version}{"\n"}message={.status.conditions[?(@.type=="Ready")].message}'

# If the Kustomization name is unknown, search by path pattern
kubectl get kustomizations.kustomize.toolkit.fluxcd.io -A \
  -o jsonpath='{range .items[*]}{.metadata.namespace}{"\t"}{.metadata.name}{"\t"}{.spec.path}{"\n"}{end}' \
  | grep <component-name>
```

**Output for diagnose-deep-dive:** Kustomization name, namespace, overlay path, HelmRelease chart + version, READY status.

---

## Phase SS2 — Flux Layer

Full Flux status and Helm history. Run in parallel:

```bash
# Full Kustomization conditions (untruncated)
kubectl describe kustomization system-services-<component-name> -n <namespace>

# Full HelmRelease conditions + events
kubectl describe helmrelease <component-name> -n <namespace>

# Helm release history (last 5 attempts)
helm history <component-name> -n <namespace> --max 5 2>/dev/null

# Current effective values rendered by Flux
helm get values <component-name> -n <namespace> 2>/dev/null

# HelmRepository the chart is pulled from
kubectl get helmrelease <component-name> -n <namespace> \
  -o jsonpath='{.spec.chart.spec.sourceRef.kind}/{.spec.chart.spec.sourceRef.name}'
# Then check that repository:
kubectl get helmrepository <repo-name> -n flux-system \
  -o jsonpath='ready={.status.conditions[?(@.type=="Ready")].status} url={.spec.url}'

# Kustomization events
kubectl get events -n <namespace> \
  --field-selector=involvedObject.name=system-services-<component-name> \
  --sort-by='.lastTimestamp'
```

**What to look for:**
- `ChartFetchFailed` → HelmRepository unreachable or chart version not published yet
- `InstallFailed` / `UpgradeFailed` → read the full message; often a CRD conflict, immutable field, or webhook rejection
- `DependencyNotReady` → one of the Kustomization's `dependsOn` entries is not ready; go to SS5
- `ValuesError` → a `valuesFrom` ConfigMap or Secret is missing; go to SS4

---

## Phase SS3 — Pod Health

```bash
# All pods for the component
kubectl get pods -n <namespace> -l app.kubernetes.io/name=<component-name> --no-headers
# Fallback if the label does not match:
kubectl get pods -n <namespace> --no-headers

# For each non-Running pod — run in parallel:
kubectl describe pod <pod-name> -n <namespace>
kubectl logs <pod-name> -n <namespace> --tail=150 2>/dev/null
kubectl logs <pod-name> -n <namespace> --previous --tail=80 2>/dev/null

# Init container logs (common for Vault-injected secrets)
kubectl logs <pod-name> -n <namespace> -c vault-agent-init --tail=80 2>/dev/null
kubectl logs <pod-name> -n <namespace> -c vault-agent --tail=50 2>/dev/null

# Pod readiness: are endpoints populated?
kubectl get endpoints -n <namespace> \
  -o custom-columns="NAME:.metadata.name,ENDPOINTS:.subsets[*].addresses[*].ip" 2>/dev/null

# Recent pod-level events
kubectl get events -n <namespace> \
  --field-selector=type=Warning \
  --sort-by='.lastTimestamp' | tail -20
```

**What to look for:**
- `CrashLoopBackOff` → read `--previous` logs; often a missing secret or misconfigured connection
- `Init:Error` / `Init:CrashLoopBackOff` → vault-agent-init failed; Vault is likely unsealed but the policy/role has no access to this path
- `Pending` → `FailedScheduling`; check resource requests vs node capacity, and PodAntiAffinity constraints
- `CreateContainerConfigError` → a referenced ConfigMap or Secret does not exist
- `ImagePullBackOff` → wrong registry URL or missing pull secret; cross-check `CONTAINER_REGISTRY_URL` in `keos-runtime-info`
- Empty endpoints → pods exist but are not Ready; the service has no healthy backends

---

## Phase SS4 — Configuration & Substitution

Verify that all configuration inputs required by the component are available.

```bash
# --- postBuild substituteFrom (Kustomization level) ---
kubectl get kustomization system-services-<component-name> -n <namespace> \
  -o jsonpath='{range .spec.postBuild.substituteFrom[*]}{.kind}{"\t"}{.name}{"\t"}optional={.optional}{"\n"}{end}'

# Check each referenced ConfigMap
kubectl get configmap keos-runtime-info -n flux-system --ignore-not-found \
  -o jsonpath='keys={range $k,$v := .data}{$k}{" "}{end}'
# (keos-runtime-info is usually in flux-system and distributed by kubernetes-replicator)

kubectl get configmap keos-runtime-info -n <namespace> --ignore-not-found \
  -o jsonpath='EXISTS={.metadata.name}'

# Check each referenced Secret
kubectl get secret keos-runtime-secrets -n <namespace> --ignore-not-found \
  -o jsonpath='EXISTS keys={range $k,$v := .data}{$k}{" "}{end}'

# --- valuesFrom (HelmRelease level) ---
kubectl get helmrelease <component-name> -n <namespace> \
  -o jsonpath='{range .spec.valuesFrom[*]}{.kind}/{.name} key={.valuesKey} optional={.optional}{"\n"}{end}'

# For each valuesFrom ConfigMap/Secret:
kubectl get configmap <cm-name> -n <namespace> --ignore-not-found -o jsonpath='EXISTS={.metadata.name}'
kubectl get secret <secret-name> -n <namespace> --ignore-not-found -o jsonpath='EXISTS={.metadata.name}'

# --- Mounted volumes (Secrets/ConfigMaps referenced in pod spec) ---
kubectl get pod <pod-name> -n <namespace> \
  -o jsonpath='{range .spec.volumes[*]}{.name}{"\t"}cm={.configMap.name}{"\t"}secret={.secret.secretName}{"\n"}{end}'
# For each: verify existence
```

**Key variables to verify for any system-service:**

| Variable | Expected source |
|---|---|
| `CLUSTER_NAME`, `CLUSTER_DOMAIN` | `keos-runtime-info` ConfigMap |
| `CONTAINER_REGISTRY_URL` | `keos-runtime-info` ConfigMap |
| `HELM_REGISTRY_URL` | `keos-runtime-info` ConfigMap |
| `STRATIO_UNIVERSE_VERSION` | `keos-runtime-info` ConfigMap |
| Component-specific passwords/tokens | `keos-runtime-secrets` Secret or Vault-injected |

---

## Phase SS5 — Dependency Chain

### Kustomization-level dependencies

```bash
# Get declared dependsOn
kubectl get kustomization system-services-<component-name> -n <namespace> \
  -o jsonpath='{range .spec.dependsOn[*]}{.namespace}{"\t"}{.name}{"\n"}{end}'

# Check each dependency's ready status
kubectl get kustomization <dep-name> -n <dep-namespace> \
  -o jsonpath='ready={.status.conditions[?(@.type=="Ready")].status} reason={.status.conditions[?(@.type=="Ready")].reason}'
```

### Foundational chain check

Almost every system-service implicitly depends on this chain. When a component fails with no obvious config error, check the chain top-down and stop at the first `READY=False`:

```bash
# Run all in parallel
kubectl get kustomization system-services-cert-manager -n keos-core \
  -o jsonpath='cert-manager: ready={.status.conditions[?(@.type=="Ready")].status}'

kubectl get kustomization system-services-etcd-vault -n keos-vault \
  -o jsonpath='etcd-vault: ready={.status.conditions[?(@.type=="Ready")].status}'

kubectl get kustomization system-services-vault-operator -n keos-vault \
  -o jsonpath='vault-operator: ready={.status.conditions[?(@.type=="Ready")].status}'

kubectl get kustomization system-services-vault -n keos-vault \
  -o jsonpath='vault: ready={.status.conditions[?(@.type=="Ready")].status}'

kubectl get pods -n keos-vault \
  -o jsonpath='{range .items[*]}{.metadata.name}{"\t"}{.status.phase}{"\n"}{end}'

kubectl exec -n keos-vault vault-0 -- vault status 2>/dev/null \
  | grep -E "Sealed|HA Enabled|Active Node"

kubectl get kustomization system-services-vault-agent-injector -n keos-core \
  -o jsonpath='vault-agent-injector: ready={.status.conditions[?(@.type=="Ready")].status}'

kubectl get kustomization system-services-secrets-operator -n keos-core \
  -o jsonpath='secrets-operator: ready={.status.conditions[?(@.type=="Ready")].status}'

kubectl get pods -n keos-core -l app.kubernetes.io/name=secrets-operator \
  -o jsonpath='{range .items[*]}{.metadata.name}{"\t"}{.status.phase}{"\n"}{end}'
```

**Chain interpretation:**
```
cert-manager → etcd-vault → vault-operator → vault → vault-agent-injector → secrets-operator
                                                ↓
                                         (all components that need Vault secrets)
```
- **Vault sealed** → vault-agent-injector cannot inject secrets → any pod with vault annotations stays in `Init:0/1`
- **secrets-operator down** → SecretsBundle/SecretsIdentity CRs not reconciled → application secrets not created
- **cert-manager down** → TLS certificates not issued → components requiring TLS cannot start

---

## Phase SS6 — Networking

```bash
# All NetworkPolicies in the component's namespace
kubectl get networkpolicies -n <namespace> \
  -o custom-columns="NAME:.metadata.name,POD-SELECTOR:.spec.podSelector.matchLabels,TYPES:.spec.policyTypes"

# Full detail of policies that restrict ingress/egress to the component
kubectl describe networkpolicy -n <namespace>

# Check if the component's pod labels match the expected NetworkPolicy podSelector
kubectl get pods -n <namespace> -l app.kubernetes.io/name=<component-name> \
  --show-labels -o jsonpath='{range .items[*]}{.metadata.name}{"\t"}{.metadata.labels}{"\n"}{end}'

# Service endpoints — are pods registered and serving traffic?
kubectl get endpoints <component-name> -n <namespace> \
  -o jsonpath='subsets={.subsets}'

# Cross-namespace: can this component reach its upstream?
# Check the upstream namespace's NetworkPolicies for ingress rules from <namespace>
kubectl get networkpolicies -n <upstream-ns> -o yaml \
  | grep -B5 -A15 "namespaceSelector"

# For Vault-dependent components: can the namespace reach keos-vault?
kubectl get networkpolicies -n keos-vault -o yaml \
  | grep -B5 -A10 "namespaceSelector"

# For components with HTTP ingress (ingress-nginx):
kubectl get ingress -n <namespace> --no-headers
kubectl describe ingress <ingress-name> -n <namespace>
```

**What to look for:**
- Pod labels that do NOT match any NetworkPolicy podSelector → unexpected policy gap (no rules = no restriction, may be intentional)
- A NetworkPolicy that selects this component's pods but blocks needed egress (e.g., port 8200 to keos-vault, port 443 to external registry)
- Empty endpoints → pods are not Ready, not a network config issue — trace to SS3 first
- Ingress without a valid TLS secret → HTTP 502 or TLS handshake failure

---

## Phase SS7 — RBAC & Permissions

```bash
# Find the ServiceAccount used by the component pods
kubectl get pods -n <namespace> -l app.kubernetes.io/name=<component-name> \
  -o jsonpath='{.items[0].spec.serviceAccountName}'

# RoleBindings in the component namespace for this SA
kubectl get rolebindings -n <namespace> \
  -o jsonpath='{range .items[?(@.subjects[0].name=="<sa-name>")]}{.metadata.name}{"\t"}{.roleRef.kind}/{.roleRef.name}{"\n"}{end}'

# ClusterRoleBindings for this SA (cross-namespace access)
kubectl get clusterrolebindings \
  -o jsonpath='{range .items[*]}{.metadata.name}{"\t"}{.roleRef.name}{"\t"}{range .subjects[*]}{.namespace}/{.name}{" "}{end}{"\n"}{end}' \
  | grep "<sa-name>"

# Inspect the ClusterRole rules
kubectl get clusterrole <clusterrole-name> -o yaml

# Test specific permissions the component is known to need
kubectl auth can-i list pods --as=system:serviceaccount:<namespace>:<sa-name> -A
kubectl auth can-i get secrets --as=system:serviceaccount:<namespace>:<sa-name> -n <namespace>
kubectl auth can-i create tokenreviews --as=system:serviceaccount:<namespace>:<sa-name>
```

**Common permission requirements by component type:**

| Component | Typical ClusterRole needs |
|---|---|
| `prometheus` | `get/list/watch` on pods, services, endpoints, nodes cluster-wide |
| `cert-manager` | `create/update` on secrets; `get/list/watch` on CertificateRequests, Issuers |
| `kyverno` | cluster-admin-level for policy enforcement webhooks |
| `external-dns` | `list/watch` on services, ingresses; `create/update` on DNS provider |
| `secrets-operator` | `create/update` on secrets; `get/list` on SecretsBundle, SecretsIdentities |
| `vault` (auth delegator) | `create` on tokenreviews and subjectaccessreviews |

**What to look for:**
- Missing ClusterRoleBinding → component cannot watch cluster-wide resources → it runs but finds nothing or crashes
- Missing RoleBinding in a specific namespace → cannot create secrets or configmaps for that tenant
- `automountServiceAccountToken: false` on pod/SA → component cannot authenticate to Kubernetes API

---

## Phase SS8 — Secret Availability

```bash
# --- Vault-injected secrets ---
# Check if the pod has vault-agent-init annotations
kubectl get pod <pod-name> -n <namespace> \
  -o jsonpath='{.metadata.annotations}' | jq 'to_entries | map(select(.key | startswith("vault"))) | from_entries'

# If vault annotations present: check vault status and agent init container logs
kubectl exec -n keos-vault vault-0 -- vault status 2>/dev/null
kubectl logs <pod-name> -n <namespace> -c vault-agent-init --tail=100 2>/dev/null

# Check the vault policy name injected (from annotation vault.hashicorp.com/role)
kubectl get pod <pod-name> -n <namespace> \
  -o jsonpath='{.metadata.annotations.vault\.hashicorp\.com/role}'

# Check Vault auth method for Kubernetes
kubectl exec -n keos-vault vault-0 -- vault auth list 2>/dev/null | grep kubernetes

# --- SecretsBundle (via secrets-operator) ---
kubectl get secretsbundles -n <namespace> --ignore-not-found
kubectl get secretsidentities -n <namespace> --ignore-not-found

# --- kubernetes-replicator distributed secrets/configmaps ---
# keos-runtime-info is replicated from flux-system to all keos-* namespaces
kubectl get configmap keos-runtime-info -n <namespace> --ignore-not-found \
  -o jsonpath='EXISTS={.metadata.name} replication-allowed={.metadata.annotations.replicator\.v1\.mittwald\.de/replication-allowed}'

kubectl get secret keos-runtime-secrets -n <namespace> --ignore-not-found \
  -o jsonpath='EXISTS={.metadata.name}'

# --- TLS certificates (cert-manager) ---
kubectl get certificates -n <namespace> --ignore-not-found
kubectl get certificaterequests -n <namespace> --ignore-not-found \
  -o jsonpath='{range .items[*]}{.metadata.name}{"\t"}{.status.conditions[?(@.type=="Ready")].reason}{"\n"}{end}'
kubectl get clusterissuers --ignore-not-found \
  -o jsonpath='{range .items[*]}{.metadata.name}{"\t"}{.status.conditions[?(@.type=="Ready")].status}{"\n"}{end}'
```

**What to look for:**
- `vault-agent-init` logs show `permission denied` → Vault policy does not grant access to this secret path
- `vault-agent-init` logs show `connection refused` or timeout → Vault is sealed or the NetworkPolicy blocks port 8200
- `SecretsBundle` not ready → secrets-operator is down (check SS5 foundational chain) or the Bundle references a non-existent Vault secret path
- `keos-runtime-info` absent in namespace → kubernetes-replicator is down or the ConfigMap has no replication annotation
- Certificate `NotReady` with reason `PendingIssuance` → ClusterIssuer is not ready (cert-manager or Vault PKI issue)

---

## Failure Patterns

| Symptom observed | Likely cause | Phases to run |
|---|---|---|
| `DependencyNotReady` in Kustomization | Upstream Kustomization not ready | SS5 → trace dependsOn chain |
| `Init:0/1` or `Init:Error` on pods with vault annotations | Vault sealed or unreachable; policy denied | SS5 (Vault check) + SS8 (vault-agent-init logs) |
| `CreateContainerConfigError` | Referenced Secret or ConfigMap missing | SS4 (valuesFrom/substituteFrom) + SS8 |
| `CrashLoopBackOff` with connection refused in logs | Cross-namespace service unreachable | SS6 (NetworkPolicy) + SS5 (upstream service health) |
| `InstallFailed: rendered manifests contain a resource that already exists` | Orphaned resource from previous release; Helm state diverged | SS2 (helm history) — identify the conflicting resource and force-reconcile or patch |
| `UpgradeFailed: cannot patch X: field is immutable` | Immutable field change in new chart version | SS2 (helm history + values diff) — identify the immutable field; resource must be recreated |
| `ChartFetchFailed` | HelmRepository unreachable or chart version not yet published | SS2 (HelmRepository status) + SS4 (HELM_REGISTRY_URL in keos-runtime-info) |
| Pods running but endpoints empty | Readiness probe failing | SS3 (pod describe + logs) — find the probe target and why it's not responding |
| Certificate stuck `PendingIssuance` | ClusterIssuer not ready (Vault PKI or ACME) | SS8 (certificate/clusterissuer status) + SS5 (cert-manager + vault health) |
| `ImagePullBackOff` | Wrong registry or missing imagePullSecret | SS4 (CONTAINER_REGISTRY_URL in keos-runtime-info) + SS3 (pod describe) |
| RBAC `Forbidden` in pod logs | Insufficient ClusterRole rules or missing binding | SS7 (rolebinding chain + can-i) |
| NetworkPolicy drops traffic silently | Egress/ingress not allowed by policy | SS6 (policy describe + cross-namespace check) |
| `keos-runtime-info` missing in namespace | kubernetes-replicator not running or ConfigMap not annotated | SS5 (kubernetes-replicator pod) + SS4 (replication annotation) |

---

## Foundational Component Quick-Check

Use this when a system-service failure has no obvious config cause — check whether a foundational component is broken upstream.

```bash
# Quick health sweep of the entire foundational layer — run all in parallel
kubectl get kustomization system-services-cert-manager -n keos-core --no-headers
kubectl get kustomization system-services-etcd-vault -n keos-vault --no-headers
kubectl get kustomization system-services-vault -n keos-vault --no-headers
kubectl get kustomization system-services-vault-agent-injector -n keos-core --no-headers
kubectl get kustomization system-services-secrets-operator -n keos-core --no-headers
kubectl get kustomization system-services-kubernetes-replicator -n keos-core --no-headers
kubectl get kustomization system-services-ingress-nginx -n keos-ingress --no-headers
kubectl get pods -n keos-vault --no-headers
kubectl get pods -n keos-core -l 'app.kubernetes.io/name in (secrets-operator,vault-agent-injector,cert-manager)' --no-headers
```

---

## Git Repository Paths

| What | Path |
|---|---|
| Component HelmRelease + HelmRepository | `keos-system-services/components/<name>/app/base/sync.yaml` |
| Size overlays (S/M/L) | `keos-system-services/components/<name>/app/overlays/<provider>/{S,M,L}/` |
| Config CRs (Vault policies, Prometheus rules, etc.) | `keos-system-services/components/<name>/config/` |
| Component wiring (Kustomization template) | `keos-use-cases/system-services/components/resourceset-<category>.yaml` |
| Namespace + NetworkPolicy definitions | `keos-use-cases/system-services/components/resourceset-<namespace-name>.yaml` |
| keos-runtime-info ConfigMap template | `keos-use-cases/system-services/runtime-info/resourceset.yaml` |
| Cluster RSIP (component enable/disable + sizing) | `keos-fleet/clusters/<cluster>/default/resourcesetinputproviders.yaml` |

---

## Cheat Sheet

```bash
# FLUX LAYER
kubectl get kustomization system-services-<name> -n <ns> -o yaml
kubectl get helmrelease <name> -n <ns>
kubectl describe helmrelease <name> -n <ns>
helm history <name> -n <ns> --max 5
helm get values <name> -n <ns>

# PODS
kubectl get pods -n <ns> -l app.kubernetes.io/name=<name>
kubectl describe pod <pod> -n <ns>
kubectl logs <pod> -n <ns> --tail=150
kubectl logs <pod> -n <ns> --previous --tail=80
kubectl logs <pod> -n <ns> -c vault-agent-init --tail=80

# CONFIGURATION
kubectl get kustomization system-services-<name> -n <ns> \
  -o jsonpath='{.spec.postBuild.substituteFrom}'
kubectl get configmap keos-runtime-info -n <ns> --ignore-not-found
kubectl get secret keos-runtime-secrets -n <ns> --ignore-not-found

# DEPENDENCIES
kubectl get kustomization system-services-<name> -n <ns> \
  -o jsonpath='{range .spec.dependsOn[*]}{.namespace}/{.name}{"\n"}{end}'
kubectl exec -n keos-vault vault-0 -- vault status
kubectl get pods -n keos-core -l app.kubernetes.io/name=secrets-operator

# NETWORKING
kubectl get networkpolicies -n <ns>
kubectl describe networkpolicy -n <ns>
kubectl get endpoints -n <ns>
kubectl get ingress -n <ns>

# RBAC
SA=$(kubectl get pods -n <ns> -l app.kubernetes.io/name=<name> -o jsonpath='{.items[0].spec.serviceAccountName}')
kubectl get rolebindings,clusterrolebindings -A -o yaml | grep -A5 "$SA"
kubectl auth can-i --list --as=system:serviceaccount:<ns>:$SA

# SECRETS
kubectl get certificates,clusterissuers -A --ignore-not-found
kubectl get secretsbundles,secretsidentities -n <ns> --ignore-not-found
kubectl logs <pod> -n <ns> -c vault-agent-init --tail=100

# EVENTS
kubectl get events -n <ns> --field-selector=type=Warning --sort-by='.lastTimestamp'
```
