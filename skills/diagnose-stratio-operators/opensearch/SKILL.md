---
name: diagnose-opensearch-operator
description: Command reference library for diagnosing the opensearch-operator and its managed CR OsCluster. Used by diagnose-deep-dive as its operator-specific command and knowledge source. Provides operator health phases (O1-O6), CR health phases (C1-C4), OpenSearch cluster health API commands, failure patterns lookup table, and git repository paths.
---

# OpenSearch Operator — Tool Library

> **Command reference used by `diagnose-deep-dive`.** Contains the commands and domain knowledge for diagnosing the opensearch-operator and OsCluster CRs. Run only the phases that `diagnose-deep-dive` requests. Do not produce a report from this file.

## Quick Reference

| Field | Value |
|---|---|
| Operator name | `opensearch-operator` |
| Kustomization | `system-services-opensearch-operator` in `keos-datastores` |
| RSIP key | `opensearchOperator` |
| Pod label | `app.kubernetes.io/name=opensearch-operator` |

### CR Inventory

| Kind | apiVersion | Depends On |
|---|---|---|
| OsCluster | `opensearch.stratio.com/v1` | opensearch-operator |

---

## Phase O0 — Quick Signal  →  [Error] [Pod State] [Operator Health]

*Always run first, before any other O/C phase. Run all commands in parallel. The output determines which phases to run next.*

```bash
# 1. Operator Kustomization (compact status)
kubectl get kustomization system-services-opensearch-operator -n keos-datastores \
  -o jsonpath='ready={.status.conditions[?(@.type=="Ready")].status} reason={.status.conditions[?(@.type=="Ready")].reason}{"\n"}msg={.status.conditions[?(@.type=="Ready")].message}'

# 2. Operator pods (count + state)
kubectl get pods -n keos-datastores -l app.kubernetes.io/name=opensearch-operator --no-headers

# 3. CR global status
kubectl get oscluster {name} -n {tenantName}-datastores \
  -o jsonpath='globalStatus={.status.globalStatus.status}'

# 4. CR Kustomization (compact status)
kubectl get kustomization apps-{cr-name} -n {tenantName}-datastores \
  -o jsonpath='ready={.status.conditions[?(@.type=="Ready")].status} reason={.status.conditions[?(@.type=="Ready")].reason}{"\n"}msg={.status.conditions[?(@.type=="Ready")].message}'
```

**Route based on O0 output:**

| O0 signal | Next phase(s) |
|---|---|
| Operator ks NotReady, `DependencyNotReady` | O4 (Vault + secrets-operator) → Cascading Failure Rule |
| Operator ks NotReady, other reason | O2 (HelmRelease full) → O5 (CRDs if "no matches for kind") |
| Operator pods not Running | O3 (full: describe + logs) + O6 (webhooks) |
| CR `globalStatus=NOK/ERROR` | C2 (CR ks full) + C3 (namespace deps) + C4 (operator logs for this CR) |
| CR ks NotReady | C2 (full) + C3 |
| CR OK but component degraded | Component deep-dive (OsCluster health API) |

---

## Phase O1 — Operator Kustomization  →  [Dependency Chain] [Operator Health]

```bash
kubectl get kustomization system-services-opensearch-operator -n keos-datastores -o yaml
```

**Look for:** `READY=False`. If reason is `DependencyNotReady`, go to Phase O4 (prerequisites).

## Phase O2 — Operator HelmRelease  →  [Source] [Operator Health]

```bash
kubectl describe helmrelease opensearch-operator -n keos-datastores
flux events --for HelmRelease/opensearch-operator -n keos-datastores
helm history opensearch-operator -n keos-datastores
helm get values opensearch-operator -n keos-datastores
```

| Reason | Meaning | Next Step |
|---|---|---|
| `ChartFetchFailed` | helm-universe registry unreachable or chart version not found | Check HelmRepository `helm-universe` |
| `InstallFailed` | CRD conflict, RBAC issue, or resource limits | Read `status.conditions[0].message` |
| `UpgradeFailed` | Schema change, immutable field, or webhook rejection | Check operator logs and previous Helm revision |

## Phase O3 — Operator Pods  →  [Pod State] [Operator Health]

```bash
kubectl get pods -n keos-datastores -l app.kubernetes.io/name=opensearch-operator
kubectl logs -n keos-datastores -l app.kubernetes.io/name=opensearch-operator --tail=300
```

**Look for:** `CrashLoopBackOff`, `ImagePullBackOff`, `Pending`. Read logs for panic traces or startup errors.

## Phase O4 — Prerequisites (secrets-operator + Vault)  →  [Dependency Chain] [Operator Health]

```bash
kubectl get pods -n keos-core -l app.kubernetes.io/name=secrets-operator
kubectl get kustomization system-services-secrets-operator -n keos-core
kubectl get pods -n keos-core -l app.kubernetes.io/name=vault-agent-injector
kubectl get kustomization system-services-vault-agent-injector -n keos-core
kubectl get pods -n keos-vault
```

**If Vault is unreachable:** opensearch-operator cannot provision secrets or TLS certificates. Fix Vault first.

## Phase O5 — CRDs  →  [Operator Health]

```bash
kubectl get crd osclusters.opensearch.stratio.com
```

**If missing:** Force-reconcile the HelmRelease — `crds.createReplace` installs CRDs on Helm install/upgrade:
```bash
flux reconcile helmrelease opensearch-operator -n keos-datastores
```

## Phase O6 — Webhooks  →  [Error] [Operator Health]

```bash
kubectl get validatingwebhookconfigurations | grep -i "os\|opensearch\|stratio"
kubectl get mutatingwebhookconfigurations | grep -i "os\|opensearch\|stratio"
```

**Symptom:** `admission webhook "..." denied the request` or `failed calling webhook` in Kustomization status.

**Fix:** If operator pod is down → fix it first. If pod is running but webhook fails → read operator logs for panic. Temporary mitigation:
```bash
kubectl rollout restart deployment opensearch-operator -n keos-datastores
```

---

## Phase C1 — CR Health Status  →  [Error]

```bash
kubectl get osclusters -n {tenantName}-datastores
kubectl get oscluster {name} -n {tenantName}-datastores -o jsonpath='{.status.globalStatus}' | jq .
kubectl describe oscluster {name} -n {tenantName}-datastores
```

Status values: `OK`/`WARNING` = operational. `NOK`/`ERROR` = failed → continue to C2.

## Phase C2 — CR Kustomization (Flux Level)  →  [Dependency Chain] [Substitution Variables]

```bash
kubectl get kustomization apps-{cr-name} -n {tenantName}-datastores -o yaml
```

**Check:**
- `spec.dependsOn` — is the upstream operator Kustomization ready?
- `spec.postBuild.substituteFrom` — are the referenced ConfigMaps and Secrets present?
- `status.conditions[0].message` — exact error

Key postBuild variable: `OSCLUSTER_NAME` — from tenant RSIP `components.opensearch[].name`.

## Phase C3 — CR Dependencies in Namespace  →  [Substitution Variables]

```bash
kubectl get configmap keos-runtime-info -n {tenantName}-datastores
kubectl get configmap {tenantName}-runtime-info -n {tenantName}-datastores
kubectl get secret {tenantName}-runtime-secrets -n {tenantName}-datastores
kubectl get secretsbundles -n {tenantName}-datastores
kubectl get secretsidentities -n {tenantName}-datastores
```

## Phase C4 — Operator Reconciliation Logs for This CR  →  [Pod State]

```bash
kubectl logs -n keos-datastores -l app.kubernetes.io/name=opensearch-operator --tail=500 | grep -i "{cr-name}"
kubectl get events -n {tenantName}-datastores --sort-by='.lastTimestamp' | grep -i "{cr-name}"
```

---

## OsCluster Deep Dive

### Key Spec Fields

| Field | Purpose | Common Issues |
|---|---|---|
| `spec.nodeGroups[].roles` | Node roles (`MANAGER`, `COORDINATOR`, `DATA`) | Missing MANAGER role → no cluster quorum |
| `spec.nodeGroups[].instances` | Nodes per group | Odd number needed for MANAGER quorum |
| `spec.nodeGroups[].storage.data` | Data PV size | Storage pressure |
| `spec.security.authentication` | Auth mode (TLS) | Certificate issues |
| `spec.security.sso` | OIDC/SSO config | SIS endpoint unreachable |
| `spec.backup.enabled` | S3 snapshot config | S3 connectivity |

### Pod-Level Diagnostics

```bash
# All OsCluster pods
kubectl get pods -n {tenantName}-datastores -l oscluster.stratio.com/oscluster-name={name}

# Check node roles
kubectl get pods -n {tenantName}-datastores -l oscluster.stratio.com/oscluster-name={name} \
  --show-labels | grep -o 'oscluster-role-[a-z]*=true'

# OpenSearch logs
kubectl logs -n {tenantName}-datastores {oscluster-pod} --tail=200
```

### Cluster Health API

Run from inside any running OsCluster pod:

```bash
# Overall health (RED / YELLOW / GREEN)
kubectl exec -n {tenantName}-datastores {oscluster-pod} -- \
  curl -sk https://localhost:9200/_cluster/health | jq .

# Node list with roles
kubectl exec -n {tenantName}-datastores {oscluster-pod} -- \
  curl -sk https://localhost:9200/_cat/nodes?v

# Red indices
kubectl exec -n {tenantName}-datastores {oscluster-pod} -- \
  curl -sk "https://localhost:9200/_cat/indices?v&health=red"

# Yellow indices
kubectl exec -n {tenantName}-datastores {oscluster-pod} -- \
  curl -sk "https://localhost:9200/_cat/indices?v&health=yellow"

# Shard allocation — why are shards unassigned?
kubectl exec -n {tenantName}-datastores {oscluster-pod} -- \
  curl -sk https://localhost:9200/_cluster/allocation/explain | jq .

# Disk usage per node
kubectl exec -n {tenantName}-datastores {oscluster-pod} -- \
  curl -sk https://localhost:9200/_cat/allocation?v
```

---

## Failure Patterns

### Operator Not Running — All OsClusters Stuck

Multiple OsClusters show NOK/ERROR simultaneously → operator pod is down. Fix the operator (O3), check Kustomization (O1), check prerequisites (O4) if `DependencyNotReady`.

**Root cause chain:** Vault down → secrets-operator can't provision → operator can't start → all CRs blocked.

### Cluster RED — Unassigned Shards

`_cluster/health` returns `status: "red"`.

1. Run `_cluster/allocation/explain` to find the root cause
2. Check node availability: is the node that held the shard missing?
3. Check disk watermark: is disk usage above 85% (high) or 90% (flood stage)?

**Fix:** Bring back missing pods, expand PVCs, or delete old indices.

### MANAGER Quorum Lost

Cluster unreachable, logs show `master not discovered yet` or `ClusterFormationFailure`.

```bash
kubectl get pods -n {tenantName}-datastores -l oscluster.stratio.com/oscluster-name={name}
# Count MANAGER role pods — must be odd and majority available
```

**Fix:** Ensure odd number of MANAGER nodes with majority Running. If pods are Pending, check anti-affinity and node capacity.

### Pod Anti-Affinity Prevents Scheduling

```bash
kubectl describe pod {oscluster-pod} -n {tenantName}-datastores
# Look for FailedScheduling with anti-affinity reason
```

**Fix:** Reduce `spec.nodeGroups[].instances` or add worker nodes.

### Storage Pressure — Disk Watermark Exceeded

Shard allocation blocked, logs show `flood stage disk watermark exceeded`.

```bash
kubectl exec -n {tenantName}-datastores {oscluster-pod} -- \
  curl -sk https://localhost:9200/_cat/allocation?v
kubectl exec -n {tenantName}-datastores {oscluster-pod} -- df -h /usr/share/opensearch/data
```

**Fix:** Delete old indices, expand PVC, or temporarily raise the watermark threshold.

### SSO / OIDC Failure

Users cannot log in, logs show `SIS endpoint unreachable` or OIDC token validation errors.

```bash
kubectl exec -n {tenantName}-datastores {oscluster-pod} -- curl -sk https://sis.keos-auth:9005/health
kubectl get oscluster {name} -n {tenantName}-datastores -o jsonpath='{.spec.security.sso}' | jq .
```

**Fix:** Verify `sis.keos-auth` service is running and accessible. Check NetworkPolicy for cross-namespace egress.

### Security Initialization Stuck

Pods running but cluster not accepting connections, logs show `waiting for security plugin initialization`.

```bash
kubectl get secretsbundles -n {tenantName}-datastores
kubectl get pods -n keos-core -l app.kubernetes.io/name=secrets-operator
```

**Fix:** Resolve secrets-operator issue. TLS certificate provisioning unblocks security plugin initialization automatically.

### CRD Not Installed

Error `no matches for kind "OsCluster" in version "opensearch.stratio.com/v1"` → check Phase O5 and force-reconcile the HelmRelease.

### Cross-Namespace Dependency Not Ready

Kustomization shows `DependencyNotReady` pointing to `system-services-opensearch-operator` → fix the operator Kustomization first.

---

## Git Repository Paths

| Resource | Path |
|---|---|
| HelmRelease | `keos-system-services/components/opensearch-operator/app/base/sync.yaml` |
| Overlays | `keos-system-services/components/opensearch-operator/app/overlays/{S,M,L}/` |
| OsCluster base | `keos-apps/components/opensearch/app/base/oscluster.yaml` |
| OsCluster overlays | `keos-apps/components/opensearch/app/overlays/{S,M,L}/` |
| Operator wiring | `keos-use-cases/system-services/components/resourceset-keos-datastores.yaml` |
| CR wiring | `keos-use-cases/apps/components/resourceset-apps-datastores.yaml` |

---

## Cheat Sheet

```bash
# OPERATOR
kubectl get kustomization system-services-opensearch-operator -n keos-datastores -o yaml
kubectl get helmrelease opensearch-operator -n keos-datastores
kubectl get pods -n keos-datastores -l app.kubernetes.io/name=opensearch-operator
kubectl logs -n keos-datastores -l app.kubernetes.io/name=opensearch-operator --tail=300
flux reconcile kustomization system-services-opensearch-operator -n keos-datastores
flux reconcile helmrelease opensearch-operator -n keos-datastores

# OSCLUSTER
kubectl get osclusters -n {tenantName}-datastores
kubectl get oscluster {name} -n {tenantName}-datastores -o jsonpath='{.status.globalStatus.status}'
kubectl get pods -n {tenantName}-datastores -l oscluster.stratio.com/oscluster-name={name}

# CLUSTER HEALTH API
kubectl exec -n {tenantName}-datastores {os-pod} -- curl -sk https://localhost:9200/_cluster/health | jq .
kubectl exec -n {tenantName}-datastores {os-pod} -- curl -sk https://localhost:9200/_cat/nodes?v
kubectl exec -n {tenantName}-datastores {os-pod} -- curl -sk "https://localhost:9200/_cat/indices?v&health=red"
kubectl exec -n {tenantName}-datastores {os-pod} -- curl -sk https://localhost:9200/_cluster/allocation/explain | jq .
kubectl exec -n {tenantName}-datastores {os-pod} -- curl -sk https://localhost:9200/_cat/allocation?v

# FLUX CR KUSTOMIZATION
kubectl get kustomization apps-{name} -n {tenantName}-datastores -o yaml
flux reconcile kustomization apps-{name} -n {tenantName}-datastores

# DEPENDENCIES
kubectl get secretsbundles,secretsidentities -n {tenantName}-datastores
kubectl get events -n {tenantName}-datastores --sort-by='.lastTimestamp'
```
