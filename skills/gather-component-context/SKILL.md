---
name: gather-component-context
description: Builds a standardized Component Context Card for any system service, Stratio application, Stratio operator, or operator CR. Gathers the component's GitOps structure, declared configuration, dependency declarations, and file coordinates — without checking live status, pod health, or resource readiness. Those belong to diagnose-triage and diagnose-deep-dive. Produces a compact, token-efficient navigation map that orients a downstream LLM to locate and operate on any component.
---

# Gather Component Context Skill

## Purpose

Produce a **Component Context Card** — a compact, structured map of a component's identity, Flux structure, declared configuration, and file coordinates.

**This skill does NOT check live state.** No pod status, HelmRelease readiness, warning event scanning, or existence verification of secrets/configmaps. Those are triage and deep-dive responsibilities. This skill answers "what is this component and where do I find everything about it" — not "what is wrong with it right now."

The card is designed to be:
- **Navigation-first**: exact file paths, RSIP keys, naming conventions — everything needed to locate and operate on the component
- **Token-efficient**: ~50 lines; fits as a prefix to any downstream LLM prompt
- **Homogeneous**: same structure across all component types (system service, Stratio app, operator, CR)
- **Read-only**: no modifications, no proposals, no status analysis

---

## Input Contract

| Parameter | Required | Example |
|---|---|---|
| `component` | Yes | `discovery`, `postgres-operator`, `cert-manager`, `s000001-postgres` |
| `namespace` | Optional | `s000001-apps`, `keos-datastores`, `keos-core` |
| `tenant` | Optional | `s000001` (inferred from namespace if not given) |
| `cluster` | Optional | `eosdev` (used to resolve RSIP file paths — ask if unknown) |

If `namespace` is not provided, run **Phase 0** to resolve it. If multiple resources match, ask the user to clarify before proceeding.

---

## Phase 0 — Identity Resolution

Run both in parallel:

```bash
# Find Kustomization(s) matching the component name
kubectl get kustomizations.kustomize.toolkit.fluxcd.io -A --no-headers \
  | grep "<component>"

# Find HelmRelease(s) matching the component name
kubectl get helmreleases.helm.toolkit.fluxcd.io -A --no-headers \
  | grep "<component>"
```

From the output, resolve:

| Field | How |
|---|---|
| `ks_name` | Kustomization name |
| `ks_ns` | Kustomization namespace |
| `hr_name` | HelmRelease name |
| `hr_ns` | HelmRelease namespace |
| `domain` | `keos-datastores` or `*-datastores` → **Operator**; `keos-*` → **System Service**; else → **Stratio App** |
| `tenant` | From namespace suffix (`s000001-apps` → `s000001`) |

**Naming conventions:**

| Domain | Kustomization name | Namespace |
|---|---|---|
| System Service | `system-services-<name>` | `keos-<service>` |
| Stratio App | `apps-<name>` | `<tenant>-<type>` |
| Operator | `system-services-<operator>` | `keos-datastores` |
| Operator CR | `apps-<cr-instance-name>` | `<tenant>-datastores` |

---

## Phase 1 — Flux Structure

Run both in parallel:

```bash
# Kustomization declared spec — path, source, declared dependencies (no status fields)
kubectl get kustomization <ks_name> -n <ks_ns> \
  -o jsonpath='path={.spec.path}{"\n"}source={.spec.sourceRef.kind}/{.spec.sourceRef.name}{"\n"}deps={range .spec.dependsOn[*]}{.namespace}/{.name}{" "}{end}'

# HelmRelease declared spec — chart identity only (no status fields)
kubectl get helmrelease <hr_name> -n <hr_ns> \
  -o jsonpath='chart={.spec.chart.spec.chart}{"\n"}version={.spec.chart.spec.version}{"\n"}source={.spec.chart.spec.sourceRef.kind}/{.spec.chart.spec.sourceRef.name}'
```

---

## Phase 2 — Configuration Declaration

```bash
# Declared substituteFrom entries and substitute variables — not verified for existence
kubectl get kustomization <ks_name> -n <ks_ns> \
  -o jsonpath='{range .spec.postBuild.substituteFrom[*]}{.kind}/{.name} optional={.optional}{"\n"}{end}---{"\n"}{.spec.postBuild.substitute}'
```

Capture:
- Each `substituteFrom` entry: kind, name (namespace is always `<ks_ns>`), optional flag
- Each `substitute` key-value pair (the inline variables block)

No existence check — record only what the Kustomization declares.

---

## Phase 3 — GitOps Map

Derive standard paths from naming conventions (no kubectl). Then run one directory scan to discover pre/post requisite overlays actually present in the repo.

### Step 3a — Source → Local repo mapping

| Source name | Local path |
|---|---|
| `keos-system-services` | `/stratio/aws/flux/keos-system-services` |
| `keos-apps` | `/stratio/aws/flux/keos-apps` |
| `keos-use-cases` | `/stratio/aws/flux/keos-use-cases` |
| `keos-fleet` | `/stratio/aws/flux/keos-fleet` |

### Step 3b — Derived paths

**Extract the component directory name** from `spec.path` (Phase 1) — it is always the path segment immediately after `components/`. Examples:
- `components/datamarket-agent/app/overlays/S` → component dir = `datamarket-agent`
- `components/postgres/app/overlays/backup/physical/s3/S` → component dir = `postgres`

**The local repo** is determined solely by `spec.sourceRef.name` using the source mapping from Step 3a — regardless of domain.

**HelmRelease file** (source-driven, not domain-driven):

| Source | HelmRelease file |
|---|---|
| `keos-system-services` | `keos-system-services/components/<component-dir>/app/base/sync.yaml` |
| `keos-apps` | `keos-apps/components/<component-dir>/app/base/helm.yaml` |

**Active overlay** (all domains):
```
<local-repo>/components/<component-dir>/<rest-of-spec.path>/kustomization.yaml
```

**Additional paths by domain:**

System Service:

| Resource | Local path |
|---|---|
| Config CRs (Vault policies, Prometheus rules, etc.) | `keos-system-services/components/<component-dir>/config/` |
| Kustomization template | `keos-use-cases/system-services/components/resourceset-<category>.yaml` |
| Cluster RSIP (enable/disable + sizing) | `keos-fleet/clusters/<cluster>/default/resourcesetinputproviders.yaml` → key: `<rsipKey>` |

Stratio App:

| Resource | Local path |
|---|---|
| Chart config env vars | `/stratio/aws/flux/charts/<component-dir>/config/<component>_env_vars.yaml` |
| Kustomization template | `keos-use-cases/apps/components/resourceset-apps-<type>.yaml` |
| Tenant RSIP (enable/disable) | `keos-fleet/clusters/<cluster>/tenants/config/<tenant>.yaml` → key: `<rsipKey>` |

Operator (in keos-datastores):

| Resource | Local path |
|---|---|
| CR base manifests | `keos-apps/components/<cr-kind-lowercase>/app/base/` |
| Operator wiring | `keos-use-cases/system-services/components/resourceset-keos-datastores.yaml` |
| CR wiring | `keos-use-cases/apps/components/resourceset-apps-datastores.yaml` |
| Cluster RSIP (operator enable/sizing) | `keos-fleet/clusters/<cluster>/default/resourcesetinputproviders.yaml` → key: `<rsipKey>` |
| Tenant RSIP (CR instances per tenant) | `keos-fleet/clusters/<cluster>/tenants/config/<tenant>.yaml` |

Operator CR (in `<tenant>-datastores`):

| Resource | Local path |
|---|---|
| CR instance overlay | `keos-apps/components/<cr-kind-lowercase>/app/overlays/…` |
| CR wiring | `keos-use-cases/apps/components/resourceset-apps-datastores.yaml` |
| Tenant RSIP CR config | `keos-fleet/clusters/<cluster>/tenants/config/<tenant>.yaml` → `components.<rsipKey>[]` |

### Step 3c — Pre/Post Requisite Discovery (Stratio App only)

Run to discover what pre/post requisite overlays are actually defined in the repository:

```bash
find /stratio/aws/flux/keos-apps/components/<name>/config/ \
  -type d \( -name "prerequisites" -o -name "postrequisites" \) 2>/dev/null | sort
```

Each result path is a `config/<feature>/<type>/` directory containing a `kustomization.yaml`. Report the full path for each. If none are found, note `(none)`.

The feature name (e.g. `talk-to-your-data`) is the intermediate directory and represents the functional group that this pre/post requisite serves.

### Step 3d — Overlay Variant Detection (all domains)

Run to identify what overlay variants the component supports beyond sizing:

```bash
find /stratio/aws/flux/<repo>/components/<name>/app/overlays/ \
  -mindepth 1 -maxdepth 1 -type d 2>/dev/null | xargs -I{} basename {} | sort
```

**Classification rule:**
- If every result is in `{S, M, L}` → **size-only** component. Omit overlay variants from both GitOps Map and Domain Context.
- If any result is NOT in `{S, M, L}` → **variant dimension exists**. Report available variants in GitOps Map (paths) and in Domain Context (meaning). The active variant is the first path segment after `overlays/` in `spec.path` from Phase 1.

For components with a two-level variant structure (e.g. `backup/physical/s3/{S,M,L}`), report the full variant path, not just the first segment.

---

### Overlay Variant Knowledge Table

Use this table to describe what each variant enables. Match by the variant name(s) found in Step 3d.

**Storage backend** — selects the external storage system this component reads from or writes to:

| Variant | What it enables |
|---|---|
| `s3` | S3-compatible object storage (AWS S3, MinIO, Ceph); requires bucket + access credentials configured in RSIP |
| `hdfs` | Hadoop Distributed File System; requires a running HDFS cluster managed by `hdfs-operator` |
| `gcs` | Google Cloud Storage; requires GCP service account + bucket |
| `local` | In-cluster PVC; no external dependency, bounded by cluster storage capacity |

**Cloud / Kubernetes platform** — adapts to the infrastructure provider's networking and IAM model:

| Variant | What it enables |
|---|---|
| `aws` | Self-managed Kubernetes on AWS EC2; uses AWS CLB/NLB via cloud-controller-manager |
| `aws-eks` / `eks` | AWS Elastic Kubernetes Service; uses IRSA, EKS-native ALB controller, and EKS IAM auth |
| `azure` | Azure Kubernetes Service; uses AKS-native integrations |
| `gcp` | Google Kubernetes Engine; uses GKE-native integrations |
| `metallb` | Bare-metal or on-premises with MetalLB for LoadBalancer IP assignment |
| `kubespray` | Self-managed Kubernetes deployed via Kubespray |
| `kind` | Local Kubernetes-in-Docker; for development environments only |

**Network advertisement** — controls how LoadBalancer IPs are advertised to the network:

| Variant | What it enables |
|---|---|
| `bgp` | Border Gateway Protocol L3 routing; requires BGP-capable upstream routers; supports multi-node failover |
| `layer2` | ARP/NDP L2 announcement; simpler setup, single-node failover at a time |

**Deployment topology** — selects the availability and resource tier:

| Variant | What it enables |
|---|---|
| `default` | Standard single-replica deployment |
| `standalone` | Single node, minimal resources; suitable for development or low-traffic workloads |
| `development` | Reduced resource requests, relaxed HA settings; not for production |
| `production` / `production-ha` | Multi-replica HA with production-grade resource sizing |
| `production-ha-performance` | Multi-replica HA tuned for high document indexing throughput |
| `ha` | High Availability (multi-replica) without external long-term storage |
| `ha-lts` | HA with Long-Term Storage; metrics/logs persisted beyond in-cluster retention via S3 |

**Kubernetes management mode** — adapts system-level DaemonSet access to the cluster type:

| Variant | What it enables |
|---|---|
| `managed-k8s` | EKS, AKS, GKE; adjusts for restricted host-path access and managed control plane |
| `self-managed-k8s` | Kubeadm, Kubespray; full node access available for log collection and system configuration |

**Identity integration** — controls which Identity Provider the component connects to:

| Variant | What it enables |
|---|---|
| `external-idp` / `external` | Connects to an existing external IDP (LDAP, Keycloak); no new IDP pod deployed |
| `internal-idp` / `internal` | Connects to the in-cluster IDP deployed by the `idp` system-service component |

**Alertmanager notification channels** — selects where alerts are sent:

| Variant | What it enables |
|---|---|
| `default` | Email / generic webhook receivers |
| `jira` | Creates Jira issues for firing alerts |
| `sns` | Publishes alerts to AWS SNS topics (integrates with PagerDuty, OpsGenie, etc.) |
| `jira-sns` | Combines Jira issue creation and SNS publishing |

**NFS security** — controls authentication at the NFS level:

| Variant | What it enables |
|---|---|
| `default` | Standard NFS without authentication |
| `kerberized` | Kerberos-authenticated NFS; required in secure enterprise Hadoop environments |

**Vault mode** — controls Vault's authentication backends:

| Variant | What it enables |
|---|---|
| `default` | Standard Vault with Kubernetes auth method only |
| `idp` | Adds OIDC auth method integrated with the cluster IDP for human operator access |

**Postgres deployment mode** — defines the PgCluster's backup and bootstrap strategy:

| Variant | What it enables |
|---|---|
| `default` | Standalone PgCluster without WAL archiving; data is in-cluster only |
| `backup/physical/s3` | PgCluster + pgBackRest WAL archiving to S3; enables Point-in-Time Recovery (PITR) |
| `backup/physical/local` | PgCluster + pgBackRest WAL archiving to in-cluster PVC |
| `restore/physical/s3` | Bootstraps PgCluster from an existing S3 pgBackRest backup; used for disaster recovery |
| `restore/physical/local` | Bootstraps PgCluster from a local PVC pgBackRest backup |

**Postgres backup method** — selects the backup strategy (for `pgbackup` / `pgrestore` components):

| Variant | What it enables |
|---|---|
| `logical` | pg_dump-based backup; portable, human-readable SQL, slower for large databases |
| `physical` | pgBackRest file-level backup; faster, supports PITR, requires pgBackRest-configured cluster |

**PgBouncer use case** — deploys a connection pool dedicated to a specific Stratio component's database:

| Variant | What it enables |
|---|---|
| `governance` | Connection pool for the Governance metadata PostgreSQL cluster |
| `gosec` | Connection pool for the GoSec audit database |
| `development` (sub-variant) | Smaller pool size; relaxed connection limits |
| `production` (sub-variant) | Full pool sizing for production load |

**OpenSearch governance-searcher topology** — selects the cluster size and HA mode:

| Variant | What it enables |
|---|---|
| `standalone` | Single node; for development or very low-traffic |
| `development` | Single node, minimal resource requests |
| `production-ha` | Multi-node cluster with replica shards; tolerates single-node failure |
| `production-ha-performance` | Multi-node cluster tuned for high document indexing throughput |

---

## Phase 4 — Domain Context

Run only the branch matching the resolved domain. This phase adds structural knowledge specific to the domain — not live status.

---

### Branch S — System Service

No kubectl commands needed.

**Namespace reference:**

| Namespace | Typical components |
|---|---|
| `keos-core` | `cert-manager`, `trust-manager`, `kyverno`, `secrets-operator`, `vault-agent-injector`, `kubernetes-replicator`, `node-operator`, `gosec-operator` |
| `keos-vault` | `vault`, `vault-operator`, `etcd-vault` |
| `keos-observability` | `prometheus`, `prometheus-operator`, `grafana`, `loki`, `fluentd`, `alertmanager`, `thanos`, `pushgateway`, `kube-state-metrics` |
| `keos-auth` | `sis`, `sis-api`, `oauth2-proxy`, `ldap-query-exporter` |
| `keos-idp` | `idp`, `idp-operator` |
| `keos-ingress` | `ingress-nginx` |
| `keos-networking` | `k8s-gateway`, `external-dns`, `metallb`, `tigera-operator` |
| `keos-storage` | `aws-efs-csi-driver`, `local-path-provisioner`, `nfs-subdir-external-provisioner` |
| `keos-ops` | `metrics-server`, `vpa`, `tenant-operator` |
| `keos-security` | `clamav` |

**Foundational dependency chain** (for dependency context, not checked):
```
cert-manager → etcd-vault → vault-operator → vault → vault-agent-injector → secrets-operator → kubernetes-replicator
```
Any system service that depends on Vault or secrets-operator inherits this chain as transitive prerequisites.

**Universal runtime config sources** (injected via `substituteFrom` into every system service Kustomization):

| Source | Namespace | Key fields |
|---|---|---|
| `ConfigMap/keos-runtime-info` | `<component-ns>` (replicated from `flux-system` by `kubernetes-replicator`) | `CLUSTER_NAME`, `CLUSTER_DOMAIN`, `CONTAINER_REGISTRY_URL`, `HELM_REGISTRY_URL`, `STRATIO_UNIVERSE_VERSION` |
| `Secret/keos-runtime-secrets` | `<component-ns>` | component-specific passwords and tokens |

---

### Branch A — Stratio App

No kubectl commands needed.

**Kubernetes resource naming conventions:**

| Resource | Name pattern |
|---|---|
| Kustomization | `apps-<app-name>` in `<tenant>-apps` (or `-genai`, `-rocket`, `-intelligence`) |
| HelmRelease | `<app-name>` (= `spec.releaseName`) |
| HelmRepository | `helm-universe` in `<tenant>-<type>` namespace |
| Prerequisite Kustomization | `apps-<app-name>-prerequisites` in same namespace (if present) |
| Prerequisite HelmRelease | `<feature>-prerequisites-<app-name>` (if present) |
| Postrequisite Kustomization | `apps-<app-name>-postrequisites` in same namespace (if present) |
| Postrequisite HelmRelease | `<feature>-postrequisites-<app-name>` (if present) |
| Live env var ConfigMaps | label `app.kubernetes.io/instance=<app-name>` in `<tenant>-<type>` |

**Pre/Post Requisite Pattern:**

Pre and post requisites are a Stratio architectural pattern for executing initialization logic that cannot be embedded in the main Helm chart. They are Flux-managed resources with enforced ordering:

| Aspect | Prerequisite | Postrequisite |
|---|---|---|
| Dependency direction | Main app `dependsOn` this | This `dependsOn` the main app |
| When it runs | Must complete before main app deploys | Runs after main app is deployed |
| Git path | `config/<feature>/prerequisites/` | `config/<feature>/postrequisites/` |
| Typical use | Infra provisioning, secrets seeding | Schema migration, data bootstrap, feature registration |

A pre/post requisite overlay typically contains three resources:
- **`job.yaml`** — a Kubernetes Job (ephemeral, run-to-completion) performing the initialization task
- **`helm.yaml`** — a HelmRelease using the `common-installable` chart, which is Stratio's standard wrapper for Job-based workloads; it applies cluster-standard security, registry, and Vault injection config to the Job
- **`gosec.yaml`** — a GoSec authorization policy granting the Job the permissions it needs

The `common-installable` chart version pattern is `<universe-version>-0` (e.g. `15.1.*-0`), independent of the app's own chart version.

**Diagnostic implication for downstream LLMs**: when a pre/post requisite fails, the Job pod logs are the primary signal — not the app's own logs. Jobs are ephemeral: look for completed or failed pods with label `job-name=<job-name>` in the tenant namespace. A failing postrequisite does not necessarily mean the main application is broken, but it means a feature group (e.g. `talk-to-your-data`) has not been fully initialized.

**Required `substitute` keys per app** (cross-reference against Phase 2 declarations to identify missing ones):

| App | Required keys |
|---|---|
| `discovery` | `PGBOUNCER_NAME`, `PGBOUNCER_NAMESPACE`, `PGCLUSTER_NAME`, `PGCLUSTER_NAMESPACE` |
| `governance`, `intelligence` | `PGBOUNCER_NAME`, `PGBOUNCER_NAMESPACE`, `PGCLUSTER_NAME`, `PGCLUSTER_NAMESPACE` |
| `virtualizer` | postgres keys + `CONNECTORS_NAME`, `CONNECTORS_NAMESPACE` |
| `genai` | postgres keys + `OSCLUSTER_NAME`, `OSCLUSTER_NAMESPACE`, `VIRTUALIZER_NAME`, `VIRTUALIZER_NAMESPACE`, `DISCOVERY_NAME`, `DISCOVERY_NAMESPACE` |
| `rocket` | postgres + virtualizer + connectors keys + `GENAI_NAME`, `GENAI_NAMESPACE` |
| `connectors`, `bdl-datarest`, `dlc-entity` | `PGBOUNCER_NAME`, `PGBOUNCER_NAMESPACE`, `PGCLUSTER_NAME`, `PGCLUSTER_NAMESPACE` |

If the app is not in this table, report the declared `substitute` block from Phase 2 as the authoritative key list.

**Universal runtime config sources** (injected into every Stratio app Kustomization via `substituteFrom`):

| Source | Namespace | Key fields |
|---|---|---|
| `ConfigMap/keos-runtime-info` | `<tenant>-<type>` | `CLUSTER_DOMAIN`, `CONTAINER_REGISTRY_URL`, `HELM_REGISTRY_URL` |
| `ConfigMap/<tenant>-runtime-info` | `<tenant>-<type>` | `TENANT_NAME`, `PGCLUSTER_NAME`, `PGBOUNCER_NAME`, and other tenant-scope vars |
| `Secret/<tenant>-runtime-secrets` | `<tenant>-<type>` | tenant credentials |

---

### Branch O — Operator

No kubectl commands needed.

**Operator registry:**

| Operator | RSIP key | Kustomization | Namespace |
|---|---|---|---|
| `postgres-operator` | `postgresOperator` | `system-services-postgres-operator` | `keos-datastores` |
| `opensearch-operator` | `opensearchOperator` | `system-services-opensearch-operator` | `keos-datastores` |
| `kafka-operator` | `kafkaOperator` | `system-services-kafka-operator` | `keos-datastores` |
| `hdfs-operator` | `hdfsOperator` | `system-services-hdfs-operator` | `keos-datastores` |

**CRDs managed:**

| Operator | CRDs |
|---|---|
| `postgres-operator` | `pgclusters.postgres.stratio.com`, `pgbouncers.postgres.stratio.com`, `pgbackuprepositories.postgres.stratio.com`, `pgbackups.postgres.stratio.com` |
| `opensearch-operator` | `osclusters.opensearch.stratio.com` |
| `kafka-operator` | `kafkas.kafka.stratio.com` (and related Kafka ecosystem CRDs) |
| `hdfs-operator` | `hdfsclusters.hdfs.stratio.com` |

**CR dependency order** (reconciliation always bottom-up):

| Operator | Reconciliation order |
|---|---|
| `postgres-operator` | operator → `PgBackupRepository` → `PgCluster` → `PgBouncer` / `PgBackup` |
| `opensearch-operator` | operator → `OsCluster` |
| `kafka-operator` | operator → `Kafka` |
| `hdfs-operator` | operator → `HdfsCluster` |

**Transitive prerequisites** (operator Kustomization `dependsOn` these):
- `system-services-vault-agent-injector` (keos-core) — Vault secret injection into operator pods
- `system-services-secrets-operator` (keos-core) — SecretsBundle reconciliation for operator secrets

---

### Branch CR — Operator CR

Run these in parallel to read the CR's declared spec (not runtime status):

```bash
# CR declared spec — reference fields showing what this CR is configured to connect to
kubectl get <cr-kind> <cr-name> -n <tenant>-datastores \
  -o jsonpath='{.spec}' 2>/dev/null

# Sibling CR names in this tenant namespace (for dependency chain navigation — names only)
kubectl get <cr-kind-plural> -n <tenant>-datastores \
  -o jsonpath='{range .items[*]}{.kind}/{.metadata.name}{"\n"}{end}' 2>/dev/null
```

**Required substitute keys per CR kind:**

| CR kind | Required substitute keys |
|---|---|
| `PgCluster` | `PGCLUSTER_NAME`, `PGCLUSTER_NAMESPACE`, `PG_BACKUP_REPOSITORY_NAME` |
| `PgBouncer` | `PGBOUNCER_NAME`, `PGBOUNCER_NAMESPACE`, `PGCLUSTER_NAME`, `PGCLUSTER_NAMESPACE` |
| `PgBackupRepository` | `PG_BACKUP_REPOSITORY_NAME`, `PG_BACKUP_REPOSITORY_NAMESPACE` |
| `PgBackup` | `PG_BACKUP_REPOSITORY_NAME`, `PGCLUSTER_NAME` |
| `OsCluster` | `OSCLUSTER_NAME`, `OSCLUSTER_NAMESPACE` |
| `Kafka` | `KAFKA_NAME`, `KAFKA_NAMESPACE` |
| `HdfsCluster` | `HDFS_NAME`, `HDFS_NAMESPACE` |

Report relevant declared spec fields (e.g., `spec.postgresql.name` for PgBouncer, `spec.instances` for PgCluster) so a downstream LLM knows which resources this CR is declared to reference.

---

## Output — Component Context Card

Render after all phases complete. Omit sections with no content.

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  COMPONENT CONTEXT  ·  <component-name>  ·  <domain>
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## Identity
  Component:   <name>
  Domain:      <System Service | Stratio App | Stratio Operator | Operator CR>
  Namespace:   <ns>
  Tenant:      <tenantName>                        ← omit if not tenant-scoped
  RSIP key:    <camelCase>                         ← key to enable/disable in RSIP

## Flux Structure
  Kustomization:  <ks-name> (<ks-ns>)
    Path:         <spec.path>
    Source:       <sourceRef.kind>/<sourceRef.name>  →  /stratio/aws/flux/<repo>
    DependsOn:    <dep-ns>/<dep-name>  <dep-ns>/<dep-name>    ← declared; omit if none
  HelmRelease:    <hr-name> (<hr-ns>)
    Chart:        <chart-name>  version=<version-string>
    Source:       <sourceRef.kind>/<sourceRef.name>

## Configuration (declared)
  substituteFrom:
    ConfigMap/<name> (<ns>)   optional=false
    Secret/<name> (<ns>)      optional=false
    (none declared)
  substitute:
    <KEY>=<value>  <KEY>=<value>
    (none declared)

## GitOps Map  [file coordinates only]
  Repository:         <source-name>  →  /stratio/aws/flux/<repo>
  HelmRelease:        <local path to helm.yaml or sync.yaml>
  Overlay (active):   <local path>/<spec.path>/kustomization.yaml
  Overlay variants:   <local path>/app/overlays/
                      ├── <variant-A>/{S,M,L}   ← ACTIVE
                      └── <variant-B>/{S,M,L}
                      (omit section entirely for size-only components)
  Config CRs:         <local path to config/>              ← System Service / Operator only
  Chart config:       <local path to _env_vars.yaml>       ← Stratio App only; omit if absent
  Prerequisites:      <local path>/config/<feature>/prerequisites/
                      Kustomization: apps-<name>-prerequisites (<ns>)
                      HelmRelease:   <feature>-prerequisites-<name> (<ns>)  chart: common-installable
                      (omit if none)
  Postrequisites:     <local path>/config/<feature>/postrequisites/
                      Kustomization: apps-<name>-postrequisites (<ns>)
                      HelmRelease:   <feature>-postrequisites-<name> (<ns>)  chart: common-installable
                      (omit if none)
  RSIP:               keos-fleet/clusters/<cluster>/default/resourcesetinputproviders.yaml
                      key: <rsipKey>
                    ← OR tenant-scoped: keos-fleet/clusters/<cluster>/tenants/config/<tenant>.yaml
                      key: <rsipKey>
  Kustomization
  template:           keos-use-cases/.../<resourceset-file.yaml>

## Domain Context  [operational knowledge only]

  ─── System Service ───
  Namespace:            <keos-ns>
  Config sources:       ConfigMap/keos-runtime-info (<ns>)
                          keys: CLUSTER_NAME  CLUSTER_DOMAIN  CONTAINER_REGISTRY_URL
                                HELM_REGISTRY_URL  STRATIO_UNIVERSE_VERSION
                        Secret/keos-runtime-secrets (<ns>)
  Foundational chain:   cert-manager → etcd-vault → vault-operator → vault
                        → vault-agent-injector → secrets-operator → kubernetes-replicator
  Overlay dimension:    <dimension name>                   ← omit for size-only components
    <variant-A>  — <one-line description from knowledge table>
    <variant-B>  — <one-line description from knowledge table>
    (active: <variant-A>)

  ─── Stratio App ───
  HelmRepository:       helm-universe (<tenant>-<type>)
  Required keys:        <KEY1>  <KEY2>  <KEY3>             ← from known table or Phase 2 substitute block
  Config sources:       ConfigMap/keos-runtime-info        →  CLUSTER_DOMAIN  CONTAINER_REGISTRY_URL
                        ConfigMap/<tenant>-runtime-info    →  TENANT_NAME  PGCLUSTER_NAME  …
                        Secret/<tenant>-runtime-secrets
  Overlay dimension:    <dimension name>                   ← omit for size-only components
    <variant-A>  — <one-line description from knowledge table>
    <variant-B>  — <one-line description from knowledge table>
    (active: <variant-A>)

  ─── Stratio Operator ───
  CRDs managed:         <crd1>  <crd2>  <crd3>
  CR dependency order:  operator → <CR-kind-1> → <CR-kind-2> → <CR-kind-3>
  Transitive prereqs:   vault-agent-injector (keos-core)  secrets-operator (keos-core)

  ─── Operator CR ───
  CR kind:              <kind>
  Operator:             <operator-name> (keos-datastores)
  CR spec refs:         <declared reference fields>
                          e.g. spec.postgresql.name=s000001-postgres
                               spec.postgresql.namespace=s000001-datastores
                               spec.instances=3
  Sibling CRs:          <kind>/<name>  <kind>/<name>        ← in same tenant namespace
  Required keys:        <KEY1>  <KEY2>
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

---

## Usage

### Called before diagnose-deep-dive

`diagnose-deep-dive` may call this skill first (Phase 0 replacement) to get the Context Card, then run its diagnostic commands with the identity, file coordinates, and dependency structure already resolved. This eliminates the current duplication between Phase 0 (identity detection) and the GitOps Context step.

### Called standalone from SDK / API mode

1. Pass component name and optionally namespace/tenant/cluster
2. This skill runs all phases and emits the Context Card
3. Feed the Context Card as a `system` message or document prefix to a downstream Claude API call
4. The downstream model can navigate files, understand component structure, and reason about configuration without requiring cluster access for orientation

### Caching

The Context Card reflects **declared configuration** — it changes only when a Git commit to a RSIP, overlay, or Kustomization spec is merged. It can be reused across an entire diagnostic session. Re-run only after a GitOps change is reconciled.

---

## Standing Rule

This skill never checks live pod status, resource readiness, warning events, or secret/configmap existence. It never commits, pushes, or modifies files. Read-only. Structure and coordinates only.
