---
name: diagnose-hdfs-operator
description: Command reference library for diagnosing the hdfs-operator and its managed HDFS CRs. Used by diagnose-deep-dive as its operator-specific command and knowledge source. Provides operator health phases (O1-O6), CR health phases (C1-C4), NameNode/DataNode/JournalNode deep-dive commands, failure patterns lookup table, and git repository paths.
---

# HDFS Operator — Tool Library

> **Command reference used by `diagnose-deep-dive`.** Contains the commands and domain knowledge for diagnosing the hdfs-operator and its CRs. Run only the phases that `diagnose-deep-dive` requests. Do not produce a report from this file.

## Quick Reference

| Field | Value |
|---|---|
| Operator name | `hdfs-operator` |
| Kustomization | `system-services-hdfs-operator` in `keos-datastores` |
| RSIP key | `hdfsOperator` |
| Pod label | `app.kubernetes.io/name=hdfs-operator` |

---

## Phase O0 — Quick Signal  →  [Error] [Pod State] [Operator Health]

*Always run first, before any other O/C phase. Run all commands in parallel. The output determines which phases to run next.*

```bash
# 1. Operator Kustomization (compact status)
kubectl get kustomization system-services-hdfs-operator -n keos-datastores \
  -o jsonpath='ready={.status.conditions[?(@.type=="Ready")].status} reason={.status.conditions[?(@.type=="Ready")].reason}{"\n"}msg={.status.conditions[?(@.type=="Ready")].message}'

# 2. Operator pods (count + state)
kubectl get pods -n keos-datastores -l app.kubernetes.io/name=hdfs-operator --no-headers

# 3. CR global status
kubectl get {kind} {name} -n {tenantName}-datastores \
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
| CR OK but component degraded | Component deep-dive (NameNode/DataNode/JournalNode) |

---

## Phase O1 — Operator Kustomization  →  [Dependency Chain] [Operator Health]

```bash
kubectl get kustomization system-services-hdfs-operator -n keos-datastores -o yaml
```

**Look for:** `READY=False`. If reason is `DependencyNotReady`, go to Phase O4 (prerequisites).

## Phase O2 — Operator HelmRelease  →  [Source] [Operator Health]

```bash
kubectl describe helmrelease hdfs-operator -n keos-datastores
flux events --for HelmRelease/hdfs-operator -n keos-datastores
helm history hdfs-operator -n keos-datastores
helm get values hdfs-operator -n keos-datastores
```

| Reason | Meaning | Next Step |
|---|---|---|
| `ChartFetchFailed` | helm-universe registry unreachable or chart version not found | Check HelmRepository `helm-universe` |
| `InstallFailed` | CRD conflict, RBAC issue, or resource limits | Read `status.conditions[0].message` |
| `UpgradeFailed` | Schema change, immutable field, or webhook rejection | Check operator logs and previous Helm revision |

## Phase O3 — Operator Pods  →  [Pod State] [Operator Health]

```bash
kubectl get pods -n keos-datastores -l app.kubernetes.io/name=hdfs-operator
kubectl logs -n keos-datastores -l app.kubernetes.io/name=hdfs-operator --tail=300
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

**If Vault is unreachable:** hdfs-operator cannot provision secrets or TLS certificates. Fix Vault first.

## Phase O5 — CRDs  →  [Operator Health]

```bash
kubectl get crd | grep hdfs.stratio.com
```

**If missing:** Force-reconcile the HelmRelease — `crds.createReplace` installs CRDs on Helm install/upgrade:
```bash
flux reconcile helmrelease hdfs-operator -n keos-datastores
```

## Phase O6 — Webhooks  →  [Error] [Operator Health]

```bash
kubectl get validatingwebhookconfigurations | grep -i "hdfs\|stratio"
kubectl get mutatingwebhookconfigurations | grep -i "hdfs\|stratio"
```

**Symptom:** `admission webhook "..." denied the request` or `failed calling webhook` in Kustomization status.

**Fix:** If operator pod is down → fix it first. Temporary mitigation:
```bash
kubectl rollout restart deployment hdfs-operator -n keos-datastores
```

---

## Phase C1 — CR Health Status  →  [Error]

```bash
# List all HDFS CRs in the tenant namespace
kubectl get $(kubectl get crd | grep hdfs.stratio.com | awk '{print $1}' | tr '\n' ',') \
  -n {tenantName}-datastores 2>/dev/null

# CR global status
kubectl get {kind} {name} -n {tenantName}-datastores -o jsonpath='{.status.globalStatus}' | jq .
kubectl describe {kind} {name} -n {tenantName}-datastores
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
kubectl logs -n keos-datastores -l app.kubernetes.io/name=hdfs-operator --tail=500 | grep -i "{cr-name}"
kubectl get events -n {tenantName}-datastores --sort-by='.lastTimestamp' | grep -i "{cr-name}"
```

---

## HDFS Component Deep Dive

### NameNode

```bash
kubectl get pods -n {tenantName}-datastores | grep namenode
kubectl logs -n {tenantName}-datastores {namenode-pod} --tail=300

# HDFS cluster report
kubectl exec -n {tenantName}-datastores {namenode-pod} -- hdfs dfsadmin -report

# Safe mode status
kubectl exec -n {tenantName}-datastores {namenode-pod} -- hdfs dfsadmin -safemode get

# Block health summary
kubectl exec -n {tenantName}-datastores {namenode-pod} -- hdfs fsck / -summary
```

### DataNode

```bash
kubectl get pods -n {tenantName}-datastores | grep datanode
kubectl logs -n {tenantName}-datastores {datanode-pod} --tail=300
kubectl exec -n {tenantName}-datastores {datanode-pod} -- df -h /hadoop/dfs/data
```

### JournalNode (HA mode)

```bash
kubectl get pods -n {tenantName}-datastores | grep journalnode
kubectl logs -n {tenantName}-datastores {journalnode-pod} --tail=200
```

### NameNode HA State

```bash
kubectl exec -n {tenantName}-datastores {namenode-pod} -- hdfs haadmin -getServiceState nn1
kubectl exec -n {tenantName}-datastores {namenode-pod} -- hdfs haadmin -getServiceState nn2
```

---

## Failure Patterns

### Operator Not Running — All HDFS CRs Stuck

Multiple CRs show NOK/ERROR simultaneously → operator pod is down. Fix the operator (O3), check Kustomization (O1), check prerequisites (O4) if `DependencyNotReady`.

**Root cause chain:** Vault down → secrets-operator can't provision → operator can't start → all CRs blocked.

### NameNode in Safe Mode

**Symptom:** All HDFS operations fail with `Name node is in safe mode`.

Safe mode is automatic after restart — wait for DataNodes to report blocks. If stuck:
```bash
hdfs dfsadmin -safemode leave
```
Only run this if data integrity is confirmed. Bringing up missing DataNodes resolves it automatically.

### DataNode Not Registering

`hdfs dfsadmin -report` shows fewer DataNodes than expected.

```bash
kubectl logs -n {tenantName}-datastores {datanode-pod} --tail=300
# Look for connection errors to NameNode service
kubectl exec -n {tenantName}-datastores {namenode-pod} -- hdfs dfsadmin -report | grep "Live datanodes"
```

**Common causes:**
- NetworkPolicy blocking DataNode → NameNode communication
- TLS/Kerberos misconfiguration — check secrets-operator provisioning
- ClusterID mismatch after pod restart: look for `Incompatible clusterIDs` in logs — delete DataNode data directory and restart

### Under-Replicated Blocks

```bash
kubectl exec -n {tenantName}-datastores {namenode-pod} -- hdfs fsck / -summary
kubectl exec -n {tenantName}-datastores {namenode-pod} -- hdfs dfsadmin -report
```

**Fix:** Bring up missing DataNode pods. HDFS re-replicates blocks automatically once DataNodes register.

### NameNode HA Failover / Split-Brain

Both NameNodes claim Active state, or neither can become Active.

1. Check JournalNode quorum — majority must be Running
2. Check fencing configuration in the HDFS CR spec (`spec.ha.fencing`)

### Storage Full

DataNode logs show `disk is full`.

```bash
kubectl exec -n {tenantName}-datastores {datanode-pod} -- df -h /hadoop/dfs/data
kubectl exec -n {tenantName}-datastores {namenode-pod} -- hdfs dfsadmin -report | grep -i "DFS Remaining"
```

**Fix:** Expand PVCs for DataNode data volumes or delete old HDFS data.

### CRD Not Installed

Error `no matches for kind "..." in version "hdfs.stratio.com/v1"` → check Phase O5 and force-reconcile the HelmRelease.

### Cross-Namespace Dependency Not Ready

Kustomization shows `DependencyNotReady` pointing to `system-services-hdfs-operator` → fix the operator Kustomization first.

---

## Git Repository Paths

| Resource | Path |
|---|---|
| HelmRelease | `keos-system-services/components/hdfs-operator/app/base/sync.yaml` |
| Overlays | `keos-system-services/components/hdfs-operator/app/overlays/{S,M,L}/` |
| Operator wiring | `keos-use-cases/system-services/components/resourceset-keos-datastores.yaml` |
| CR wiring | `keos-use-cases/apps/components/resourceset-apps-datastores.yaml` |

---

## Cheat Sheet

```bash
# OPERATOR
kubectl get kustomization system-services-hdfs-operator -n keos-datastores -o yaml
kubectl get helmrelease hdfs-operator -n keos-datastores
kubectl get pods -n keos-datastores -l app.kubernetes.io/name=hdfs-operator
kubectl logs -n keos-datastores -l app.kubernetes.io/name=hdfs-operator --tail=300
flux reconcile kustomization system-services-hdfs-operator -n keos-datastores
flux reconcile helmrelease hdfs-operator -n keos-datastores

# HDFS CRs
kubectl get crd | grep hdfs.stratio.com
kubectl get $(kubectl get crd | grep hdfs.stratio.com | awk '{print $1}' | tr '\n' ',') \
  -n {tenantName}-datastores 2>/dev/null

# NAMENODE
kubectl get pods -n {tenantName}-datastores | grep namenode
kubectl exec -n {tenantName}-datastores {namenode-pod} -- hdfs dfsadmin -report
kubectl exec -n {tenantName}-datastores {namenode-pod} -- hdfs dfsadmin -safemode get
kubectl exec -n {tenantName}-datastores {namenode-pod} -- hdfs fsck / -summary

# DATANODE
kubectl get pods -n {tenantName}-datastores | grep datanode
kubectl exec -n {tenantName}-datastores {datanode-pod} -- df -h /hadoop/dfs/data

# HA
kubectl exec -n {tenantName}-datastores {namenode-pod} -- hdfs haadmin -getServiceState nn1
kubectl exec -n {tenantName}-datastores {namenode-pod} -- hdfs haadmin -getServiceState nn2

# FLUX CR KUSTOMIZATION
kubectl get kustomization apps-{name} -n {tenantName}-datastores -o yaml
flux reconcile kustomization apps-{name} -n {tenantName}-datastores

# DEPENDENCIES
kubectl get secretsbundles,secretsidentities -n {tenantName}-datastores
kubectl get events -n {tenantName}-datastores --sort-by='.lastTimestamp'
```
