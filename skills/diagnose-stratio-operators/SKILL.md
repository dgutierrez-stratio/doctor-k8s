---
name: diagnose-stratio-operators
description: Operator detection module used internally by diagnose-deep-dive. Runs 4 kubectl commands to identify which Stratio operator domain is involved, then returns the matching tool-skill path. Does not collect diagnostics, does not produce a report.
---

# Stratio Operator Detection Module

> **Used by `diagnose-deep-dive` only.** Run the detection commands to identify the failing operator domain, then load the matching tool-skill as a command reference. Do not run diagnostic phases here — that is `diagnose-deep-dive`'s job.

## Detection Commands

Run all four in parallel:

```bash
# Operator Kustomizations — which are not ready?
kubectl get kustomizations.kustomize.toolkit.fluxcd.io -n keos-datastores --no-headers

# Operator HelmReleases — which are failing?
kubectl get helmreleases.helm.toolkit.fluxcd.io -n keos-datastores --no-headers

# Operator pods — which are not Running?
kubectl get pods -n keos-datastores --no-headers

# Tenant CR Kustomizations — which datastores namespaces have failures?
kubectl get kustomizations.kustomize.toolkit.fluxcd.io -A --no-headers | grep datastores
```

## Operator → Tool-Skill Map

Based on the detection results, load the matching tool-skill and pass it to `diagnose-deep-dive` as its operator command reference.

| Failing resource matches | Tool-skill to load |
|---|---|
| `postgres-operator`, `PgCluster`, `PgBouncer`, `PgBackupRepository`, `PgBackup` | `/stratio/aws/flux/doctor-k8s/skills/diagnose-stratio-operators/postgres/SKILL.md` |
| `opensearch-operator`, `OsCluster` | `/stratio/aws/flux/doctor-k8s/skills/diagnose-stratio-operators/opensearch/SKILL.md` |
| `kafka-operator`, Kafka CRDs | `/stratio/aws/flux/doctor-k8s/skills/diagnose-stratio-operators/kafka/SKILL.md` |
| `hdfs-operator`, HDFS CRDs | `/stratio/aws/flux/doctor-k8s/skills/diagnose-stratio-operators/hdfs/SKILL.md` |
