---
name: deployment
description: ClickHouse deployment and installation - choosing between ClickHouse Cloud and self-managed, installing via apt/deb, yum/rpm, tgz, Docker, or the curl quick-install script, production config layout (config.d, macros, listen_host), deployment topologies from single node to 1 shard/2 replicas and 2 shards/2 replicas with ClickHouse Keeper placement, hardware sizing (CPU, RAM ratios, disks, network), OS tuning, SharedMergeTree and Cloud tiers, version lifecycle (stable vs LTS), and the Kubernetes operator. Use when installing ClickHouse, provisioning servers, choosing a cluster topology, sizing hardware, running ClickHouse in Docker or Kubernetes, or deciding between Cloud and self-hosted.
---

# ClickHouse Deployment

This skill covers getting ClickHouse into production: what the engine is good (and bad) at,
every documented installation method, production configuration layout, reference topologies
(single node → 1S2R → 2S2R with Keeper), hardware sizing from the official guides, ClickHouse
Cloud vs self-managed trade-offs, and release/version strategy.

## Architecture in one minute

ClickHouse is "a high-performance, column-oriented SQL database management system (DBMS) for
online analytical processing (OLAP)". Columns are stored sequentially, so queries read only the
columns they need; adjacent same-type values compress well (6–10x typical for clickstream data).
Speed comes from: immutable insert-created parts with no insert/SELECT synchronization,
merge-time computation (Replacing/Aggregating/TTL merges — "sometimes 1000x" query speedup),
sparse primary-key index + projections + skipping indices for data pruning, vectorized SIMD
execution, and parallelization across cores and nodes. Documented example: 100M-row scan
answered in 92 ms (~1 billion rows/s).

Not an OLTP database: statements are generally not ACID-atomic (MVCC snapshot isolation over
versioned parts); inserts must be batched (tens of thousands to millions of rows); the sparse
primary key is NOT unique per row (one index entry per ~8,192 rows or 10 MB — no point-lookup
semantics); updates/deletes are asynchronous mutations. `index_granularity` is 8192 rows.

## Decision guide: install method

| Scenario | Method |
|---|---|
| Managed, zero-ops | ClickHouse Cloud (sizing, scaling, security, upgrades handled) |
| Production server, Debian/Ubuntu | apt packages (`stable` or `lts` repo) |
| Production server, RHEL/CentOS/SUSE | yum/dnf/zypper packages |
| Other Linux / no package manager | tgz archives |
| Local development / evaluation | `curl https://clickhouse.com/ \| sh` (single binary; explicitly non-production) |
| Containers | Docker `clickhouse/clickhouse-server` |
| Ad-hoc SQL over files, no server | `clickhouse local` |

System requirements: disable the OS swap file in production; the binary needs at least 2.5 GB of
disk; clusters need at least 10 Gbit network ("critical for processing distributed queries ...
and for replication"). Storage estimate: avg row size x planned rows, divided by measured
compression, multiplied by replica count.

## Installation

Debian/Ubuntu:

```bash
sudo apt-get install -y apt-transport-https ca-certificates curl gnupg
curl -fsSL 'https://packages.clickhouse.com/rpm/lts/repodata/repomd.xml.key' | \
  sudo gpg --dearmor -o /usr/share/keyrings/clickhouse-keyring.gpg
ARCH=$(dpkg --print-architecture)
echo "deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg arch=${ARCH}] \
  https://packages.clickhouse.com/deb stable main" | \
  sudo tee /etc/apt/sources.list.d/clickhouse.list
sudo apt-get update
sudo apt-get install -y clickhouse-server clickhouse-client
sudo service clickhouse-server start
clickhouse-client   # or: clickhouse-client --password
```

`stable` may be replaced with `lts`. Version pinning (all packages same version):
`sudo apt-get install clickhouse-server=21.8.5.7 clickhouse-client=21.8.5.7
clickhouse-common-static=21.8.5.7`.

RPM-based:

```bash
sudo yum install -y yum-utils
sudo yum-config-manager --add-repo https://packages.clickhouse.com/rpm/clickhouse.repo
sudo yum install -y clickhouse-server clickhouse-client
sudo systemctl enable clickhouse-server && sudo systemctl start clickhouse-server
```

(openSUSE/SLES: `sudo zypper addrepo -r https://packages.clickhouse.com/rpm/clickhouse.repo -g`.)
Specific version: append `-22.8.7.34` to package names.

Packages: `clickhouse-common-static` (binaries), `clickhouse-common-static-dbg` (debug symbols),
`clickhouse-server` (symlink + default config), `clickhouse-client` (client tools),
`clickhouse-keeper` (only on dedicated Keeper nodes — Keeper is bundled with the server package
otherwise; enable with `sudo systemctl enable clickhouse-keeper && sudo systemctl start
clickhouse-keeper`).

Quick install (non-production; Linux and macOS, installs to `~/.local/bin`):

```bash
curl https://clickhouse.com/ | sh
./clickhouse            # clickhouse-local: SQL over files, temporary data
./clickhouse server     # persistent server
./clickhouse client     # client for a running server
```

tgz archives and Docker: see `references/docker-install.md`. macOS is covered by the quick-install
script and tgz page; Gatekeeper "developer cannot be verified" errors have a linked KB fix.

## Production configuration layout

Keep `/etc/clickhouse-server/config.xml` unmodified; put all customization in
`/etc/clickhouse-server/config.d/*.xml` (merged alphabetically; also protects settings from being
overwritten during upgrades). Users in `users.d/`. Keeper uses
`/etc/clickhouse-keeper/keeper_config.xml` + `keeper_config.d/`. A per-node cluster config
carries: `logger`, `display_name`, `listen_host` (`0.0.0.0` in cluster examples; docs describe
`::` for all interfaces), `http_port` 8123, `tcp_port` 9000, `user_directories`,
`remote_servers`, `zookeeper` (Keeper client section), and per-node `macros`:

```xml
<macros>
    <shard>01</shard>
    <replica>01</replica>
</macros>
```

Macros expand in engine parameters as `{shard}`/`{replica}`, plus built-ins `{database}`,
`{table}`, `{uuid}`. Gotcha: if a table's Keeper path uses `{database}`/`{table}`, renaming the
table makes the path invalid and the table goes read-only.

Key documented ports: 8123 HTTP, 8443 HTTPS, 9000 native TCP, 9440 native TLS, 9009 interserver
replication, 9010 interserver TLS, 9004 MySQL, 9005 PostgreSQL, 9100 gRPC, 9181 Keeper
(recommended), 9234 Keeper Raft, 9281 Keeper TLS, 9363 Prometheus, 2181 ZooKeeper.

## Deployment topologies

| Topology | Servers | Use case |
|---|---|---|
| Single node | 1 | Default start; no Keeper unless using Replicated tables |
| 1 shard, 2 replicas (`cluster_1S_2R`) | 2 CH + 3 Keeper | HA; surviving replica serves reads and writes, offline node auto-syncs on return |
| 2 shards, 1 replica (`cluster_2S_1R`) | 2 CH + 3 Keeper | Scale-out; losing a host stops query serving |
| 2 shards, 2 replicas (`cluster_2S_2R`) | 4 CH + 3 Keeper | Recommended production layout — tolerates one node loss without interruption |

Keeper placement: "we strongly recommend using dedicated hosts for ClickHouse Keeper in
production" (or at least separate disks — Keeper is very sensitive to disk latency); colocated/
embedded (`<keeper_server>` in the server config) is fine for tests. 3 Keeper nodes tolerate 1
failure, 5 tolerate 2; "4GB RAM is generally enough for each Keeper server until your ClickHouse
Servers grow large."

Complete XML sets (server config, keeper_config, macros per node, docker-compose, DDL,
verification): `references/topology-configs.md`. For engine-level replication mechanics, use the
`clickhouse-expert:replication-sharding` skill.

## Hardware sizing (from the official sizing guide)

- CPU by workload: low-latency customer-facing → AWS i3/i4i (IO-optimized); high concurrency
  (100+ QPS) → C-series; data warehousing → R-type. Target 10–20% CPU utilization for
  analytical workloads.
- Memory:CPU ratios — M-type 4 GB:1 core; R-type 8 GB:1 core; C-type 2 GB:1 core.
- Memory:storage ratios — low volume 1:1 (min 8 GB); high retention 1:100–1:130; frequent access
  1:30–1:50. OSS tips: 32 GB+ recommended; 128 GB+ for interactive queries over large data.
- Disks: provisioned-IOPS SSD for performance; general-purpose SSD or SSD+HDD tiering for cost;
  prefer many servers with local drives over disk shelves; HDD RAID-6 preferred (mdadm); SSD
  RAID-0 acceptable when replication provides safety; ext4 with `noatime` ("most reliable"), XFS
  fine; no NFS, no compressed/encrypted filesystems, no FAT/exFAT.
- Replicas: "At least three replicas per shard (or two replicas with Amazon EBS)"; scale
  vertically before horizontally.
- Network: at least 10 Gbit if possible.
- OS tuning: disable swap; CPU governor `performance`; transparent huge pages `madvise`;
  `vm.overcommit_memory` 0 or 1; exclude `/var/lib/clickhouse` from antivirus; hypervisors use
  `cpu_mode=host-passthrough`.

## ClickHouse Cloud vs self-managed

Cloud: separation of compute and storage over object storage (S3/GCS/Azure Blob) with local
caching; automatic scaling, hibernation/idling, HA by default, transparent replication; MBB
(make-before-break) scaling and upgrades. Tables use **SharedMergeTree** automatically — write
plain `ENGINE = MergeTree` (or omit it); never write `Replicated*` or `Shared*` prefixes
yourself. SharedMergeTree stores metadata centrally in Keeper, uses asynchronous leaderless
replication, supports hundreds of replicas; all inserts are quorum inserts (no
`insert_quorum` needed).

Cloud unsupported/different: XML configuration files (SQL settings profiles only); ClickHouse
Keeper not user-accessible; sharding topics don't apply (Parallel Replicas replace sharding,
object storage replaces replicas for HA); interfaces limited to HTTPS, native, MySQL wire;
dictionary sources limited to PostgreSQL/MySQL/ClickHouse/Redis/MongoDB/HTTP; experimental
features disabled; named collections unsupported; Kerberos/LDAP/SSL X.509 unavailable; UDFs in
beta. Modified defaults: `max_parts_in_total` 10,000 (self-managed 100,000);
`max_table_size_to_drop` 1 TB (self-managed 50 GB); `max_concurrent_queries` 1,000 in Cloud —
the self-managed default is docs-conflicted (compatibility page says 100, settings reference
says 0 = unlimited); check `system.server_settings`. Tiers: Basic (single replica, <=1 TB),
Scale (default; multi-AZ, autoscaling, default new service = 3 replicas x 4 vCPU/16 GiB),
Enterprise (custom profiles, SSO, CMEK, scheduled upgrades, HIPAA/PCI).

Choose self-managed when you need XML-level control, Keeper access, unsupported integrations, or
non-cloud infrastructure; choose Cloud to offload sizing/scaling/upgrades/backups.

## Version lifecycle

- **Stable**: released approximately monthly; recommended default; the three latest releases get
  diagnostics support and bug-fix backports.
- **LTS**: released twice annually, supported one year post-release; for orgs restricting
  frequent updates. (Specific LTS months are not documented — do not assume.)
- **Testing/prestable**: evaluation only.
- Repo channel: `stable` or `lts` in the apt/rpm source line.
- Process from the docs: pre-production environment mirroring production topology; automated
  testing; staged rollout (canary/blue-green); changelog review before every upgrade. Cluster
  compatibility window is ~one year (2 LTS versions); mixing wider ranges risks instability and
  irreversible downgrades. The `compatibility` setting (default `""`) pins behavior defaults; in
  Cloud it is retained from service-creation date.

For the rolling-upgrade runbook, use the `clickhouse-expert:operations-monitoring` skill. For
backups, use the `clickhouse-expert:backup-restore` skill.

## Kubernetes

A ClickHouse Kubernetes Operator deploys ClickHouse and Keeper clusters via CRDs. Current
operator docs show kinds `ClickHouseCluster` and `KeeperCluster` (apiVersion
`clickhouse.com/v1alpha1`); shards x replicas produce pods (3 replicas x 2 shards = 6 pods) with
PVCs and headless Services. Caveat: the older Altinity-derived `clickhouse-operator` uses
different CRD names (`ClickHouseInstallation`) — verify which operator is installed before
emitting YAML. Keeper HTTP control (`http_control`, `/ready`) supports Kubernetes probes.

## Common pitfalls

1. Running production from the quick-install binary — docs mark it non-production.
2. Docker without `--ulimit nofile=262144:262144` — required for proper operation.
3. Swap left enabled in production.
4. Customizations placed in `config.xml` instead of `config.d/` — lost on upgrade.
5. Keeper colocated on busy ClickHouse disks — Keeper is disk-latency sensitive.
6. Version pinning must cover all packages (`clickhouse-server`, `-client`,
   `-common-static`) at the same version.
7. Writing `ReplicatedMergeTree` or replication arguments in ClickHouse Cloud — the platform
   manages replication; use plain MergeTree.
8. 1 Gb networking for replicated/distributed clusters — works but "much worse" for patching
   replicas with tens of TB or heavy distributed queries.
9. amd64 Docker image requires x86-64-v3 (AVX2 etc.); arm64 requires ARMv8.2-A — older CPUs fail.
10. `clickhouse-local`/`SYSTEM START LISTEN` listeners are unauthenticated by default — bind to
    loopback only.

## When to read the references

- Read `references/topology-configs.md` for the complete XML sets (server config.d, users.d,
  keeper_config.xml, macros per node), docker-compose pattern, DDL, and verification queries for
  the 1S2R and 2S2R topologies.
- Read `references/docker-install.md` for the full Docker reference (tags, env vars, volumes,
  networking, init scripts, capabilities, non-root) plus tgz-archive installation.

## Sources

- https://clickhouse.com/docs/about-clickhouse
- https://clickhouse.com/docs/concepts/why-clickhouse-is-so-fast
- https://clickhouse.com/docs/concepts/core-concepts/academic-overview
- https://clickhouse.com/docs/get-started/setup/install
- https://clickhouse.com/docs/get-started/setup/self-managed/debian-ubuntu
- https://clickhouse.com/docs/get-started/setup/self-managed/redhat
- https://clickhouse.com/docs/get-started/setup/self-managed/other-linux
- https://clickhouse.com/docs/get-started/setup/self-managed/quick-install
- https://clickhouse.com/docs/get-started/setup/self-managed/docker
- https://clickhouse.com/docs/concepts/features/configuration/server-config/configuration-files
- https://clickhouse.com/docs/concepts/features/security/network-ports
- https://clickhouse.com/docs/guides/oss/deployment-and-scaling/examples/1-shard-2-replicas
- https://clickhouse.com/docs/guides/oss/deployment-and-scaling/examples/2-shards-2-replicas
- https://clickhouse.com/docs/architecture/cluster-deployment
- https://clickhouse.com/docs/guides/oss/best-practices/sizing-and-hardware-recommendations
- https://clickhouse.com/docs/guides/oss/best-practices/tips
- https://clickhouse.com/docs/cloud/reference/architecture
- https://clickhouse.com/docs/cloud/reference/shared-merge-tree
- https://clickhouse.com/docs/whats-new/cloud-compatibility
- https://clickhouse.com/docs/products/cloud/features/cloud-tiers
- https://clickhouse.com/docs/faq/operations/production
- https://clickhouse.com/docs/guides/oss/update
- https://clickhouse.com/docs/products/kubernetes-operator/guides/configuration
