---
name: diagnose-kafka-operator
description: Command reference library for diagnosing the kafka-operator and its managed Kafka CRs. Used by diagnose-deep-dive as its operator-specific command and knowledge source. Provides operator health phases (O1-O6), CR health phases (C1-C4), Kafka broker/ZooKeeper/KRaft deep-dive commands, failure patterns lookup table, and git repository paths.
---

# Kafka Operator — Tool Library

> **Command reference used by `diagnose-deep-dive`.** Contains the commands and domain knowledge for diagnosing the kafka-operator and its CRs. Run only the phases that `diagnose-deep-dive` requests. Do not produce a report from this file.

## Quick Reference

| Field | Value |
|---|---|
| Operator name | `kafka-operator` |
| Kustomization | `system-services-kafka-operator` in `keos-datastores` |
| RSIP key | `kafkaOperator` |
| Pod label | `app.kubernetes.io/name=kafka-operator` |

---

## Phase O0 — Quick Signal  →  [Error] [Pod State] [Operator Health]

*Always run first, before any other O/C phase. Run all commands in parallel. The output determines which phases to run next.*

```bash
# 1. Operator Kustomization (compact status)
kubectl get kustomization system-services-kafka-operator -n keos-datastores \
  -o jsonpath='ready={.status.conditions[?(@.type=="Ready")].status} reason={.status.conditions[?(@.type=="Ready")].reason}{"\n"}msg={.status.conditions[?(@.type=="Ready")].message}'

# 2. Operator pods (count + state)
kubectl get pods -n keos-datastores -l app.kubernetes.io/name=kafka-operator --no-headers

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
| CR OK but component degraded | Component deep-dive (Kafka broker/ZooKeeper/KRaft) |

---

## Phase O1 — Operator Kustomization  →  [Dependency Chain] [Operator Health]

```bash
kubectl get kustomization system-services-kafka-operator -n keos-datastores -o yaml
```

**Look for:** `READY=False`. If reason is `DependencyNotReady`, go to Phase O4 (prerequisites).

## Phase O2 — Operator HelmRelease  →  [Source] [Operator Health]

```bash
kubectl describe helmrelease kafka-operator -n keos-datastores
flux events --for HelmRelease/kafka-operator -n keos-datastores
helm history kafka-operator -n keos-datastores
helm get values kafka-operator -n keos-datastores
```

| Reason | Meaning | Next Step |
|---|---|---|
| `ChartFetchFailed` | helm-universe registry unreachable or chart version not found | Check HelmRepository `helm-universe` |
| `InstallFailed` | CRD conflict, RBAC issue, or resource limits | Read `status.conditions[0].message` |
| `UpgradeFailed` | Schema change, immutable field, or webhook rejection | Check operator logs and previous Helm revision |

## Phase O3 — Operator Pods  →  [Pod State] [Operator Health]

```bash
kubectl get pods -n keos-datastores -l app.kubernetes.io/name=kafka-operator
kubectl logs -n keos-datastores -l app.kubernetes.io/name=kafka-operator --tail=300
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

**If Vault is unreachable:** kafka-operator cannot provision secrets or TLS certificates. Fix Vault first.

## Phase O5 — CRDs  →  [Operator Health]

```bash
kubectl get crd | grep kafka.stratio.com
```

**If missing:** Force-reconcile the HelmRelease — `crds.createReplace` installs CRDs on Helm install/upgrade:
```bash
flux reconcile helmrelease kafka-operator -n keos-datastores
```

## Phase O6 — Webhooks  →  [Error] [Operator Health]

```bash
kubectl get validatingwebhookconfigurations | grep -i "kafka\|stratio"
kubectl get mutatingwebhookconfigurations | grep -i "kafka\|stratio"
```

**Symptom:** `admission webhook "..." denied the request` or `failed calling webhook` in Kustomization status.

**Fix:** If operator pod is down → fix it first. Temporary mitigation:
```bash
kubectl rollout restart deployment kafka-operator -n keos-datastores
```

---

## Phase C1 — CR Health Status  →  [Error]

```bash
# List all Kafka CRs in the tenant namespace
kubectl get $(kubectl get crd | grep kafka.stratio.com | awk '{print $1}' | tr '\n' ',') \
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
kubectl logs -n keos-datastores -l app.kubernetes.io/name=kafka-operator --tail=500 | grep -i "{cr-name}"
kubectl get events -n {tenantName}-datastores --sort-by='.lastTimestamp' | grep -i "{cr-name}"
```

---

## Kafka Broker Deep Dive

```bash
# Broker pods
kubectl get pods -n {tenantName}-datastores | grep kafka

# Broker logs
kubectl logs -n {tenantName}-datastores {kafka-broker-pod} --tail=300

# Topics list
kubectl exec -n {tenantName}-datastores {kafka-broker-pod} -- \
  kafka-topics.sh --bootstrap-server localhost:9092 --list

# Topic details
kubectl exec -n {tenantName}-datastores {kafka-broker-pod} -- \
  kafka-topics.sh --bootstrap-server localhost:9092 --describe --topic {topic-name}

# Under-replicated partitions
kubectl exec -n {tenantName}-datastores {kafka-broker-pod} -- \
  kafka-topics.sh --bootstrap-server localhost:9092 --describe --under-replicated-partitions

# Consumer group lag
kubectl exec -n {tenantName}-datastores {kafka-broker-pod} -- \
  kafka-consumer-groups.sh --bootstrap-server localhost:9092 --describe --group {group-name}
```

### ZooKeeper / KRaft

```bash
kubectl get pods -n {tenantName}-datastores | grep -E "zookeeper|kraft"
kubectl logs -n {tenantName}-datastores {zookeeper-pod} --tail=200
```

---

## Failure Patterns

### Operator Not Running — All Kafka CRs Stuck

Multiple CRs show NOK/ERROR simultaneously → operator pod is down. Fix the operator (O3), check Kustomization (O1), check prerequisites (O4) if `DependencyNotReady`.

**Root cause chain:** Vault down → secrets-operator can't provision → operator can't start → all CRs blocked.

### Broker Pods Not Starting

```bash
kubectl describe pod {kafka-broker-pod} -n {tenantName}-datastores
kubectl logs -n {tenantName}-datastores {kafka-broker-pod} --previous --tail=200
```

**Common causes:**
- PVC provisioning failure — check StorageClass and PVC events
- Anti-affinity preventing scheduling — check node count vs. replica count in CR spec
- Vault/secrets-operator not provisioning TLS — check SecretsBundle status

### ZooKeeper / KRaft Quorum Loss

Brokers log `Unable to connect to ZooKeeper` or KRaft errors about no leader elected.

**Fix:** Ensure majority of ZooKeeper/KRaft nodes are Running. Check anti-affinity constraints and node capacity.

### Under-Replicated Partitions

`--describe` shows `Leader: none` or ISR count less than Replicas count.

**Fix:** Identify the missing broker and fix its pod. If the broker is permanently gone, reassign partitions.

### CRD Not Installed

Error `no matches for kind "..." in version "kafka.stratio.com/v1"` → check Phase O5 and force-reconcile the HelmRelease.

### Cross-Namespace Dependency Not Ready

Kustomization shows `DependencyNotReady` pointing to `system-services-kafka-operator` → fix the operator Kustomization first.

---

## Git Repository Paths

| Resource | Path |
|---|---|
| HelmRelease | `keos-system-services/components/kafka-operator/app/base/sync.yaml` |
| Overlays | `keos-system-services/components/kafka-operator/app/overlays/{S,M,L}/` |
| Operator wiring | `keos-use-cases/system-services/components/resourceset-keos-datastores.yaml` |
| CR wiring | `keos-use-cases/apps/components/resourceset-apps-datastores.yaml` |

---

## Cheat Sheet

```bash
# OPERATOR
kubectl get kustomization system-services-kafka-operator -n keos-datastores -o yaml
kubectl get helmrelease kafka-operator -n keos-datastores
kubectl get pods -n keos-datastores -l app.kubernetes.io/name=kafka-operator
kubectl logs -n keos-datastores -l app.kubernetes.io/name=kafka-operator --tail=300
flux reconcile kustomization system-services-kafka-operator -n keos-datastores
flux reconcile helmrelease kafka-operator -n keos-datastores

# KAFKA CRs
kubectl get crd | grep kafka.stratio.com
kubectl get $(kubectl get crd | grep kafka.stratio.com | awk '{print $1}' | tr '\n' ',') \
  -n {tenantName}-datastores 2>/dev/null

# BROKER
kubectl get pods -n {tenantName}-datastores | grep kafka
kubectl exec -n {tenantName}-datastores {broker-pod} -- \
  kafka-topics.sh --bootstrap-server localhost:9092 --describe --under-replicated-partitions

# FLUX CR KUSTOMIZATION
kubectl get kustomization apps-{name} -n {tenantName}-datastores -o yaml
flux reconcile kustomization apps-{name} -n {tenantName}-datastores

# DEPENDENCIES
kubectl get secretsbundles,secretsidentities -n {tenantName}-datastores
kubectl get events -n {tenantName}-datastores --sort-by='.lastTimestamp'
```
