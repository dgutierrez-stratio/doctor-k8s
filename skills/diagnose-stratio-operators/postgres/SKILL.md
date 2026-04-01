---
name: diagnose-postgres-operator
description: Command reference library for diagnosing the postgres-operator and its managed CRs (PgCluster, PgBouncer, PgBackupRepository, PgBackup, PgRestore). Used by diagnose-deep-dive as its operator-specific command and knowledge source. Provides operator health phases (O1-O6), CR health phases (C1-C4), Patroni/pgBackRest deep-dive commands, failure patterns lookup table, and git repository paths.
---

# Postgres Operator — Tool Library

> **Command reference used by `diagnose-deep-dive`.** Contains the commands and domain knowledge for diagnosing the postgres-operator and its CRs. Run only the phases that `diagnose-deep-dive` requests. Do not produce a report from this file.

## Quick Reference

| Field | Value |
|---|---|
| Operator name | `postgres-operator` |
| Kustomization | `system-services-postgres-operator` in `keos-datastores` |
| RSIP key | `postgresOperator` |
| Pod label | `app.kubernetes.io/name=postgres-operator` |

### CR Inventory and Dependency Order

| Kind | apiVersion | Depends On |
|---|---|---|
| PgBackupRepository | `postgres.stratio.com/v1` | postgres-operator |
| PgCluster | `postgres.stratio.com/v1` | postgres-operator + PgBackupRepository |
| PgBouncer | `postgres.stratio.com/v1` | postgres-operator + PgCluster |
| PgBackup | `postgres.stratio.com/v1` | postgres-operator + PgCluster (+ PgBackupRepository for physical) |

**Always trace failures bottom-up: operator → PgBackupRepository → PgCluster → PgBouncer/PgBackup.**

---

## Phase O0 — Quick Signal  →  [Error] [Pod State] [Operator Health]

*Always run first, before any other O/C phase. Run all commands in parallel. The output determines which phases to run next.*

```bash
# 1. Operator Kustomization (compact status)
kubectl get kustomization system-services-postgres-operator -n keos-datastores \
  -o jsonpath='ready={.status.conditions[?(@.type=="Ready")].status} reason={.status.conditions[?(@.type=="Ready")].reason}{"\n"}msg={.status.conditions[?(@.type=="Ready")].message}'

# 2. Operator pods (count + state)
kubectl get pods -n keos-datastores -l app.kubernetes.io/name=postgres-operator --no-headers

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
| CR OK but component degraded | Component deep-dive (Patroni) |

---

## Phase O1 — Operator Kustomization  →  [Dependency Chain] [Operator Health]

```bash
kubectl get kustomization system-services-postgres-operator -n keos-datastores -o yaml
```

**Look for:** `READY=False`. If reason is `DependencyNotReady`, go to Phase O4 (prerequisites).

## Phase O2 — Operator HelmRelease  →  [Source] [Operator Health]

```bash
kubectl describe helmrelease postgres-operator -n keos-datastores
flux events --for HelmRelease/postgres-operator -n keos-datastores
helm history postgres-operator -n keos-datastores
helm get values postgres-operator -n keos-datastores
```

| Reason | Meaning | Next Step |
|---|---|---|
| `ChartFetchFailed` | helm-universe registry unreachable or chart version not found | Check HelmRepository `helm-universe` |
| `InstallFailed` | CRD conflict, RBAC issue, or resource limits | Read `status.conditions[0].message` |
| `UpgradeFailed` | Schema change, immutable field, or webhook rejection | Check operator logs and previous Helm revision |

## Phase O3 — Operator Pods  →  [Pod State] [Operator Health]

```bash
kubectl get pods -n keos-datastores -l app.kubernetes.io/name=postgres-operator
kubectl logs -n keos-datastores -l app.kubernetes.io/name=postgres-operator --tail=300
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

**If Vault is unreachable:** postgres-operator cannot initialize secrets or generate certificates. Fix Vault first, then operator will reconcile.

## Phase O5 — CRDs  →  [Operator Health]

```bash
kubectl get crd pgclusters.postgres.stratio.com
kubectl get crd pgbouncers.postgres.stratio.com
kubectl get crd pgbackuprepositories.postgres.stratio.com
kubectl get crd pgbackups.postgres.stratio.com
```

**If missing:** Force-reconcile the HelmRelease — `crds.createReplace` installs CRDs on Helm install/upgrade:
```bash
flux reconcile helmrelease postgres-operator -n keos-datastores
```

## Phase O6 — Webhooks  →  [Error] [Operator Health]

```bash
kubectl get validatingwebhookconfigurations | grep -i "pg\|postgres\|stratio"
kubectl get mutatingwebhookconfigurations | grep -i "pg\|postgres\|stratio"
```

**Symptom:** `admission webhook "..." denied the request` or `failed calling webhook` in Kustomization status.

**Fix:** If operator pod is down → fix it first. If pod is running but webhook fails → read operator logs for panic. Temporary mitigation:
```bash
kubectl rollout restart deployment postgres-operator -n keos-datastores
```

---

## Phase C1 — CR Health Status  →  [Error]

```bash
kubectl get pgclusters,pgbouncers,pgbackuprepositories,pgbackups -n {tenantName}-datastores

kubectl get pgcluster {name} -n {tenantName}-datastores -o jsonpath='{.status.globalStatus}' | jq .
kubectl get pgbouncer {name} -n {tenantName}-datastores -o jsonpath='{.status.globalStatus}' | jq .
kubectl get pgbackuprepository {name} -n {tenantName}-datastores -o jsonpath='{.status.globalStatus}' | jq .
kubectl get pgbackup {name} -n {tenantName}-datastores -o jsonpath='{.status.globalStatus}' | jq .
```

Status values: `OK`/`WARNING` = operational. `NOK`/`ERROR` = failed → continue to C2.

## Phase C2 — CR Kustomization (Flux Level)  →  [Dependency Chain] [Substitution Variables]

Every CR instance is managed by a Kustomization named `apps-{cr-name}` in the tenant datastores namespace.

```bash
kubectl get kustomization apps-{cr-name} -n {tenantName}-datastores -o yaml
```

**Check:**
- `spec.dependsOn` — is the upstream CR Kustomization ready?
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

**Key postBuild variables:**

| Variable | Source |
|---|---|
| `PGCLUSTER_NAME` | Tenant RSIP `components.postgres[].name` |
| `PGCLUSTER_NAMESPACE` | `{tenantName}-datastores` |
| `PG_BACKUP_REPOSITORY_NAME` | Tenant RSIP `components.pgbackuprepository[].name` |
| `PGBOUNCER_NAME` | Tenant RSIP `components.pgbouncer[].name` |

## Phase C4 — Operator Reconciliation Logs for This CR  →  [Pod State]

```bash
kubectl logs -n keos-datastores -l app.kubernetes.io/name=postgres-operator --tail=500 | grep -i "{cr-name}"
kubectl get events -n {tenantName}-datastores --sort-by='.lastTimestamp' | grep -i "{cr-name}"
kubectl describe pgcluster {name} -n {tenantName}-datastores
```

---

## PgCluster Deep Dive

### Key Spec Fields

| Field | Purpose | Common Issues |
|---|---|---|
| `spec.instances` | Replicas (1=standalone, 3=HA) | Insufficient nodes for anti-affinity |
| `spec.security.authentication` | Auth mode (CERT) | Certificate not issued by cert-manager |
| `spec.patroni.dcs` | Patroni consensus config | Failover parameters too aggressive/conservative |
| `spec.storage.data.resources.requests.storage` | PV size | PVC full, cannot expand |
| `spec.bootstrap.type` | Init method (initdb or restore) | Restore source not available |
| `spec.backup.walArchiver` | WAL archiving to pgBackRest | S3 connectivity for WAL shipping |

### Pod-Level Diagnostics

```bash
kubectl get pods -n {tenantName}-datastores -l pgcluster.stratio.com/pgcluster-name={name}

# Patroni HA status
kubectl exec -n {tenantName}-datastores {pgcluster-pod} -- patronictl list
kubectl exec -n {tenantName}-datastores {pgcluster-pod} -- patronictl history

# PostgreSQL logs
kubectl logs -n {tenantName}-datastores {pgcluster-pod} -c postgres --tail=200

# Replication lag
kubectl exec -n {tenantName}-datastores {pgcluster-pod} -- psql -U postgres -c \
  "SELECT pid, client_addr, state, sent_lsn, write_lsn, flush_lsn, replay_lsn FROM pg_stat_replication;"

# Storage usage
kubectl exec -n {tenantName}-datastores {pgcluster-pod} -- df -h /pgdata
```

### Common PgCluster Failures

| Symptom | Cause | Fix |
|---|---|---|
| Pod Pending | Anti-affinity cannot be satisfied | Reduce `spec.instances` or add nodes |
| PVC full | WAL accumulation or data growth | Expand PVC; check `spec.backup.walArchiver` |
| Patroni failover loop | Timeline divergence | Run `patronictl list`; reinitialize lagging replica with `patronictl reinit {cluster} {member}` |
| Certificate errors | cert-manager Certificate or ClusterIssuer issue | Check Certificate resource in namespace |
| Bootstrap stuck on restore | Restore source not available | Check PgBackupRepository status and S3 bucket accessibility |

---

## PgBouncer Deep Dive

### Key Spec Fields

| Field | Purpose | Common Issues |
|---|---|---|
| `spec.postgresql.name` | Target PgCluster name | Name mismatch → connection failure |
| `spec.postgresql.namespace` | Target PgCluster namespace | Namespace mismatch |
| `spec.postgresql.connectionMode` | `PRIMARY` or `REPLICA` | Wrong mode for workload |
| `spec.config.default_pool_size` | Pool size | Too small for application load |
| `spec.config.max_client_conn` | Max client connections | Exceeded by application |

```bash
kubectl get pods -n {tenantName}-datastores -l pgbouncer.stratio.com/pgbouncer-name={name}
kubectl logs -n {tenantName}-datastores -l pgbouncer.stratio.com/pgbouncer-name={name} --tail=200

# Pool status (from inside PgBouncer pod)
kubectl exec -n {tenantName}-datastores {pgbouncer-pod} -- psql -p 6432 -U pgbouncer pgbouncer -c "SHOW POOLS;"
kubectl exec -n {tenantName}-datastores {pgbouncer-pod} -- psql -p 6432 -U pgbouncer pgbouncer -c "SHOW STATS;"
```

### Common PgBouncer Failures

| Symptom | Cause | Fix |
|---|---|---|
| CrashLoopBackOff | PgCluster not ready, or name/namespace mismatch in spec | Fix PgCluster first; verify `spec.postgresql.name` and `spec.postgresql.namespace` |
| Connection refused | PgCluster service not created, or TLS cert issue | `kubectl get svc -n {tenantName}-datastores \| grep {pgcluster-name}` |
| Pool exhaustion | Too many application connections | Increase `spec.config.max_client_conn` |

---

## PgBackupRepository Deep Dive

```bash
kubectl get pgbackuprepository {name} -n {tenantName}-datastores -o yaml
kubectl get pods -n {tenantName}-datastores -l pgbackuprepository.stratio.com/pgbackuprepository-name={name}

# pgBackRest repository info
kubectl exec -n {tenantName}-datastores {repo-pod} -- pgbackrest info
```

### Common Failures

| Symptom | Cause | Fix |
|---|---|---|
| S3 errors in status | Credentials expired | Check SecretsBundle: `kubectl get secretsbundles -n {tenantName}-datastores` |
| Connectivity errors | S3 bucket unreachable | Verify endpoint config in CR spec and network policy |
| Storage unbounded | Retention policy not enforced | Check `spec.pgbackrest.config` retention settings |

---

## PgBackup / PgRestore Deep Dive

```bash
kubectl get pgbackup {name} -n {tenantName}-datastores -o yaml
kubectl get pods -n {tenantName}-datastores -l pgbackup.stratio.com/pgbackup-name={name}
kubectl logs -n {tenantName}-datastores -l pgbackup.stratio.com/pgbackup-name={name} --tail=200
```

### Common Failures

| Symptom | Cause | Fix |
|---|---|---|
| Backup never triggers | `spec.schedule` cron syntax wrong | Verify cron expression; check operator logs |
| Backup job fails | PgCluster not healthy | Fix PgCluster first |
| Physical backup fails | PgBackupRepository not ready | Fix PgBackupRepository first |
| Restore fails | Backup chain broken or target timestamp unavailable | Run `pgbackrest info` in repo pod; verify backup set exists |

---

## Failure Patterns

### Operator Not Running — All CRs Stuck

Multiple CRs show NOK/ERROR simultaneously → operator pod is down. Fix the operator (O3), check Kustomization (O1), check prerequisites (O4) if `DependencyNotReady`.

**Root cause chain:** Vault down → secrets-operator can't provision → operator can't start → all CRs blocked.

### CRD Not Installed

Error `no matches for kind "PgCluster" in version "postgres.stratio.com/v1"` → check Phase O5 and force-reconcile the HelmRelease.

### CR Stuck — Vault Connectivity

Operator logs show `vault connection refused`, `certificate verify failed`, or `token expired` → check Vault pods in `keos-vault`, network from `keos-datastores` to `vault.keos-core:8200`.

### CR Stuck — Secrets Not Available

Operator logs show `secret not found` or `secretsbundle not ready` → check SecretsBundle status and secrets-operator health (Phase O4).

### Cross-Namespace Dependency Not Ready

Kustomization shows `DependencyNotReady` pointing to `system-services-postgres-operator` in `keos-datastores` → fix the operator Kustomization first.

### PgBouncer Can't Connect to PgCluster

1. Verify `spec.postgresql.name` and `spec.postgresql.namespace` match the actual PgCluster
2. Check PgCluster is healthy
3. Check PgCluster service exists: `kubectl get svc -n {tenantName}-datastores | grep {pgcluster-name}`

### PgBackup Failing — Dependency Chain

Fix lowest failing component first: PgBackupRepository → PgCluster → operator.

### Patroni Split-Brain / Failover Loop

```bash
kubectl exec -n {tenantName}-datastores {pgcluster-pod} -- patronictl list
kubectl exec -n {tenantName}-datastores {pgcluster-pod} -- patronictl history
```

If a replica has fallen too far behind: `patronictl reinit {cluster} {member}`. Check `spec.patroni.dcs` for overly aggressive `ttl` or `loop_wait` values.

---

## Git Repository Paths

| Resource | Path |
|---|---|
| HelmRelease | `keos-system-services/components/postgres-operator/app/base/sync.yaml` |
| Overlays | `keos-system-services/components/postgres-operator/app/overlays/{S,M,L}/` |
| PgCluster base | `keos-apps/components/postgres/app/base/pgcluster.yaml` |
| PgCluster overlays | `keos-apps/components/postgres/app/overlays/backup/physical/s3/{S,M,L}/` |
| PgBouncer | `keos-apps/components/pgbouncer/app/base/pgbouncer.yaml` |
| PgBackupRepository | `keos-apps/components/pgbackuprepository/app/base/pgbackuprepository.yaml` |
| PgBackup | `keos-apps/components/pgbackup/app/base/pgbackup.yaml` |
| PgRestore | `keos-apps/components/pgrestore/app/base/pgrestore.yaml` |
| Operator wiring | `keos-use-cases/system-services/components/resourceset-keos-datastores.yaml` |
| CR wiring | `keos-use-cases/apps/components/resourceset-apps-datastores.yaml` |

---

## Cheat Sheet

```bash
# OPERATOR
kubectl get kustomization system-services-postgres-operator -n keos-datastores -o yaml
kubectl get helmrelease postgres-operator -n keos-datastores
kubectl get pods -n keos-datastores -l app.kubernetes.io/name=postgres-operator
kubectl logs -n keos-datastores -l app.kubernetes.io/name=postgres-operator --tail=300
flux reconcile kustomization system-services-postgres-operator -n keos-datastores
flux reconcile helmrelease postgres-operator -n keos-datastores

# ALL CRs IN TENANT NAMESPACE
kubectl get pgclusters,pgbouncers,pgbackuprepositories,pgbackups -n {tenantName}-datastores

# PGCLUSTER
kubectl get pgcluster {name} -n {tenantName}-datastores -o jsonpath='{.status.globalStatus.status}'
kubectl get pods -n {tenantName}-datastores -l pgcluster.stratio.com/pgcluster-name={name}
kubectl exec -n {tenantName}-datastores {pg-pod} -- patronictl list
kubectl exec -n {tenantName}-datastores {pg-pod} -- psql -U postgres -c "SELECT * FROM pg_stat_replication;"
kubectl exec -n {tenantName}-datastores {pg-pod} -- df -h /pgdata

# PGBOUNCER
kubectl get pgbouncer {name} -n {tenantName}-datastores -o jsonpath='{.status.globalStatus.status}'
kubectl get pods -n {tenantName}-datastores -l pgbouncer.stratio.com/pgbouncer-name={name}
kubectl exec -n {tenantName}-datastores {pgbouncer-pod} -- psql -p 6432 -U pgbouncer pgbouncer -c "SHOW POOLS;"

# PGBACKUPREPOSITORY
kubectl get pgbackuprepository {name} -n {tenantName}-datastores -o jsonpath='{.status.globalStatus.status}'
kubectl exec -n {tenantName}-datastores {repo-pod} -- pgbackrest info

# PGBACKUP
kubectl get pgbackup {name} -n {tenantName}-datastores -o jsonpath='{.status.globalStatus.status}'
kubectl logs -n {tenantName}-datastores -l pgbackup.stratio.com/pgbackup-name={name} --tail=200

# FLUX CR KUSTOMIZATIONS
kubectl get kustomization apps-{name} -n {tenantName}-datastores -o yaml
flux reconcile kustomization apps-{name} -n {tenantName}-datastores

# DEPENDENCIES
kubectl get secretsbundles,secretsidentities -n {tenantName}-datastores
kubectl get events -n {tenantName}-datastores --sort-by='.lastTimestamp'
```
