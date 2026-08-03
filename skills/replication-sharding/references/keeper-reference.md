# ClickHouse Keeper Reference

Contents:
1. Purpose and guarantees
2. Deployment modes and ports
3. keeper_server configuration (full)
4. coordination_settings defaults
5. raft_configuration
6. Feature flags
7. Client config on ClickHouse servers (`<zookeeper>`)
8. TLS to Keeper/ZooKeeper
9. Four-letter-word (4LW) commands
10. clickhouse-keeper-client
11. system.zookeeper introspection
12. Migrating from ZooKeeper
13. Recovery after quorum loss
14. Sizing and placement guidance

## 1. Purpose and guarantees

"ClickHouse Keeper provides the coordination system for data replication and distributed DDL
queries execution. ClickHouse Keeper is compatible with Apache ZooKeeper." Written in C++ using
RAFT (vs ZooKeeper's Java/ZAB). Default guarantees match ZooKeeper: linearizable writes,
non-linearizable reads (linearizable reads opt-in via the `quorum_reads` coordination setting).

- Client/server protocol is ZooKeeper-compatible; the **interserver protocol, snapshots and log
  formats are incompatible** — a mixed ZooKeeper/Keeper cluster is impossible.
- External (non-ClickHouse) integrations against Keeper are not supported.
- ACL schemes supported: `world`, `auth`, `digest` (same as ZooKeeper).
- Replicated databases must use the `Atomic` database engine.
- Keeper is not user-accessible in ClickHouse Cloud (platform-managed).

## 2. Deployment modes and ports

- **Bundled/embedded**: add `<keeper_server>` to the ClickHouse server `config.xml`.
- **Standalone** (recommended for production, dedicated hosts):

```bash
clickhouse-keeper --config /etc/clickhouse-keeper/config.xml
# or
clickhouse keeper --config /etc/clickhouse-keeper/config.xml
```

Standalone Keeper config file: `/etc/clickhouse-keeper/keeper_config.xml` (own `keeper_config.d/`).
Packages: `clickhouse-keeper` package only on dedicated Keeper nodes (Keeper is bundled with the
server package otherwise). Enable: `sudo systemctl enable clickhouse-keeper && sudo systemctl
start clickhouse-keeper`.

Ports:

| Port | Role |
|---|---|
| 2181 | `tcp_port` documented default (ZooKeeper-compatible) |
| 9181 | Recommended/standard Keeper client port in all OSS deployment guides |
| 9234 | Raft/interserver port (`raft_configuration/server/port`) in all guides |
| 9281 | Secure SSL Keeper client port (`tcp_port_secure`) |

## 3. keeper_server configuration (full)

Top-level parameters:

| Parameter | Default | Purpose |
|---|---|---|
| `tcp_port` | `2181` | Client connection port (guides use 9181) |
| `tcp_port_secure` | — | SSL client port (9281 in the SSL guide) |
| `server_id` | — | Unique identifier of this Keeper node (1, 2, 3, …) |
| `log_storage_path` | — | Coordination logs directory |
| `snapshot_storage_path` | — | Coordination snapshots directory |
| `enable_reconfiguration` | `False` | Dynamic cluster reconfiguration via `reconfig` |
| `max_memory_usage_soft_limit` | calculated (~90% of physical memory) | Keeper max memory, bytes |
| `max_memory_usage_soft_limit_ratio` | `0.9` | Ratio form of the soft limit |
| `cgroups_memory_observer_wait_time` | 15 s | cgroup memory observation interval |
| `digest_enabled` | `True` | Real-time data consistency check |
| `hostname_checks_enabled` | `true` | Hostname validation |
| `enable_ipv6` | `true` | IPv6 support |
| `four_letter_word_white_list` | `conf, cons, crst, envi, ruok, srst, srvr, stat, wchs, dirs, mntr, isro, rcvr, apiv, csnp, lgif, rqld, ydld` | Allowed 4LW commands (element name may vary by version — verify on your release) |

Deployment-guide Keeper config (used by 1S2R/2S1R/2S2R examples; `server_id` unique per node):

```xml
<clickhouse replace="true">
    <logger>
        <level>information</level>
        <log>/var/log/clickhouse-keeper/clickhouse-keeper.log</log>
        <errorlog>/var/log/clickhouse-keeper/clickhouse-keeper.err.log</errorlog>
        <size>1000M</size>
        <count>3</count>
    </logger>
    <listen_host>0.0.0.0</listen_host>
    <keeper_server>
        <tcp_port>9181</tcp_port>
        <server_id>1</server_id>
        <log_storage_path>/var/lib/clickhouse/coordination/log</log_storage_path>
        <snapshot_storage_path>/var/lib/clickhouse/coordination/snapshots</snapshot_storage_path>
        <coordination_settings>
            <operation_timeout_ms>10000</operation_timeout_ms>
            <session_timeout_ms>30000</session_timeout_ms>
            <raft_logs_level>information</raft_logs_level>
        </coordination_settings>
        <raft_configuration>
            <server><id>1</id><hostname>clickhouse-keeper-01</hostname><port>9234</port></server>
            <server><id>2</id><hostname>clickhouse-keeper-02</hostname><port>9234</port></server>
            <server><id>3</id><hostname>clickhouse-keeper-03</hostname><port>9234</port></server>
        </raft_configuration>
    </keeper_server>
</clickhouse>
```

HTTP control endpoint (Kubernetes probes):

```xml
<keeper_server>
    <http_control>
        <port>9182</port>
        <!-- <secure_port>9443</secure_port> -->
    </http_control>
</keeper_server>
```

`http_control.readiness.endpoint` default `/ready`, returns e.g.
`{ "status": "ok", "details": { "role": "leader", "hasLeader": true } }`. `GET /dashboard` serves
a Keeper dashboard (cluster status, storage browsing, command execution).

Prometheus export for Keeper uses the same `<prometheus>` section as the server
(port 9363, endpoint `/metrics`).

## 4. coordination_settings defaults

| Parameter | Default |
|---|---|
| `operation_timeout_ms` | `10000` |
| `min_session_timeout_ms` | `10000` |
| `session_timeout_ms` | `100000` |
| `dead_session_check_period_ms` | `500` |
| `heart_beat_interval_ms` | `500` |
| `election_timeout_lower_bound_ms` | `1000` |
| `election_timeout_upper_bound_ms` | `2000` |
| `rotate_log_storage_interval` | `100000` |
| `reserved_log_items` | `100000` |
| `snapshot_distance` | `100000` |
| `snapshots_to_keep` | `3` |
| `stale_log_gap` | `10000` |
| `fresh_log_gap` | `200` |
| `max_requests_batch_size` | `100` |
| `force_sync` | `true` |
| `quorum_reads` | `false` |
| `auto_forwarding` | `true` |
| `shutdown_timeout` | `5000` |
| `startup_timeout` | `30000` |
| `async_replication` | `false` |
| `latest_logs_cache_size_threshold` | `1GiB` |
| `commit_logs_cache_size_threshold` | `500MiB` |
| `raft_logs_level` | log level (`trace` in the docs example) |

Tuning documented for large clusters / post-ZooKeeper migration (re-verify recommended values on
your version):

| Setting | Default | Recommended | Notes |
|---|---|---|---|
| `max_requests_batch_size` | `100` | `10000` | High part/shard counts |
| `force_sync` | `true` | `false` | Better throughput (durability trade-off) |
| `compress_logs` | `false` | `true` | Reduce disk I/O |
| `compress_snapshots_with_zstd_format` | `true` | — | Already the default |

"It's best to store logs on non-busy nodes."

## 5. raft_configuration

Each `<server>` entry requires:

| Field | Meaning |
|---|---|
| `id` | Server identifier; must match that node's own `server_id` |
| `hostname` | Hostname/IP/FQDN (prefer hostnames if addresses can change) |
| `port` | Interserver (Raft) port — 9234 in all guides |
| `can_become_leader` | Default `true`; set `false` to make the node a learner |

A cluster-level `secure` parameter enables encrypted internode communication. Warnings: keep the
`server_id` → `hostname` mapping consistent when changing topology; never shuffle or reuse IDs.

Fault tolerance: 3 nodes tolerate 1 failure; 5 tolerate 2; a single node has no redundancy
(testing only). Recommended production minimum: 3 nodes (one may be a tiebreaker without data).

## 6. Feature flags

```xml
<keeper_server>
    <feature_flags>
        <multi_read>0</multi_read>
        <check_not_exists>1</check_not_exists>
    </feature_flags>
</keeper_server>
```

Defaults: `multi_read` 1, `filtered_list` 1, `check_not_exists` 1, `create_if_not_exists` 1,
`remove_recursive` 1.

## 7. Client config on ClickHouse servers (`<zookeeper>`)

```xml
<zookeeper>
    <node><host>example1</host><port>2181</port></node>
    <node><host>example2</host><port>2181</port></node>
    <session_timeout_ms>30000</session_timeout_ms>
    <operation_timeout_ms>10000</operation_timeout_ms>
    <root>/path/to/zookeeper/node</root>
    <identity>user:password</identity>
    <zookeeper_load_balancing>random</zookeeper_load_balancing>
    <use_xid_64>false</use_xid_64>
    <pass_opentelemetry_tracing_context>false</pass_opentelemetry_tracing_context>
</zookeeper>
```

- `root` (optional): chroot for ClickHouse znodes. `identity` (optional): digest credentials.
- `fallback_session_lifetime` (optional): default range ~3–6 hours when falling back to a
  non-primary Keeper node.
- Auxiliary clusters: `<auxiliary_zookeepers><zookeeper2>...` then
  `ENGINE = ReplicatedMergeTree('zookeeper2:path', 'replica_name')` — different tables' metadata
  can live in different Keeper/ZooKeeper clusters.
- For very large deployments, separate ZooKeeper clusters per shard are possible but "this has
  not proven necessary based on production clusters with approximately 300 servers."

## 8. TLS to Keeper/ZooKeeper

Server-side client SSL config (openSSL `<client>` section):

```xml
<client>
    <certificateFile>/etc/clickhouse-server/client.crt</certificateFile>
    <privateKeyFile>/etc/clickhouse-server/client.key</privateKeyFile>
    <loadDefaultCAFile>true</loadDefaultCAFile>
    <cacheSessions>true</cacheSessions>
    <disableProtocols>sslv2,sslv3</disableProtocols>
    <preferServerCiphers>true</preferServerCiphers>
    <invalidCertificateHandler>
        <name>RejectCertificateHandler</name>
    </invalidCertificateHandler>
</client>
```

```xml
<zookeeper>
    <node>
        <host>localhost</host>
        <port>2281</port>
        <secure>1</secure>
    </node>
</zookeeper>
```

Secure ports: 2281 for ZooKeeper, 9281 for Keeper. Verification: server logs show
`secure://localhost:2281`. ZooKeeper 3.5.2+ requires the `ssl.keyStore.*` / `ssl.trustStore.*`
JVM properties.

## 9. Four-letter-word (4LW) commands

```bash
echo mntr | nc localhost 9181
```

| Command | Response | Purpose |
|---|---|---|
| `ruok` | `imok` | Server running in non-error state |
| `mntr` | metric list | Cluster health monitoring (includes leader/follower role) |
| `srvr` | server details | Full server information |
| `stat` | brief summary | Server + connected clients |
| `srst` | confirmation | Reset server statistics |
| `conf` | configuration | Serving configuration |
| `cons` | connection list | All client connections/sessions |
| `crst` | confirmation | Reset connection/session statistics |
| `envi` | environment | Serving environment details |
| `dirs` | bytes | Snapshot and log file total sizes |
| `isro` | `ro`/`rw` | Read-only mode check |
| `wchs` / `wchc` / `wchp` | watches | Watch summary / by session / by path |
| `dump` | list | Outstanding sessions + ephemeral nodes (leader only) |
| `csnp` | log index | Schedule snapshot creation |
| `lgif` | indices/terms | Keeper log information |
| `rqld` | status | Request to become leader |
| `ydld` | status | Yield leadership, become follower |
| `ftfl` | flags list | Feature flags status |
| `pfev` | events | Collected event metrics |
| `rcvr` | — | Enter recovery mode (quorum-loss procedure) |

## 10. clickhouse-keeper-client

```bash
./clickhouse-keeper-client -h localhost -p 9181 --connection-timeout 30 --session-timeout 30 --operation-timeout 30
```

Options: `-q/--query` (omit for interactive), `-h/--host` (default `localhost`), `-p/--port`
(default `9181`), `-c/--config-file` (default `config.xml`), `--password`, `--identity` (digest
auth), `--connection-timeout`/`--session-timeout`/`--operation-timeout` (default `10s` each),
`--history-file` (default `~/.keeper-client-history`), `--log-level` (default `information`),
`--no-confirmation` (default false interactive / true query mode).

Interactive commands: `ls '[path]'`, `cd`, `get`, `get_stat`, `set '[path]' <value> [version]`,
`create '[path]' <value> [mode]`, `touch`, `rm '[path]' [version]`, `rmr '[path]' [limit]`,
`exists`, `cp`/`cpr`/`mv`/`mvr`, `watch`, `sync`, `reconfig <add|remove|set> "<arg>" [version]`,
`flwc <command>` (run a 4LW), `delete_stale_backups`, `find_super_nodes`, `find_big_family`,
`help`.

## 11. system.zookeeper introspection

Exists only when Keeper/ZooKeeper is configured. Queries MUST include `path =` or `path IN`:

```sql
SELECT *
FROM system.zookeeper
WHERE path = '/clickhouse/tables/01-08/visits/replicas'
FORMAT Vertical
```

Columns: `name`, `path`, `value`, `zookeeperName`, `dataLength`, `numChildren`, `ctime`, `mtime`,
`version`, `cversion`, `aversion`, `czxid`, `mzxid`, `pzxid`, `ephemeralOwner`.

## 12. Migrating from ZooKeeper

"Migration requires stopping data ingestion. Plan a maintenance window." Requires ZooKeeper 3.4+.

1. Stop ClickHouse data ingestion.
2. Stop background tasks on all nodes: `SYSTEM STOP MERGES;` Record baseline metrics.
3. Stop all ZooKeeper nodes (optional: restart the leader first for a consistent snapshot).
4. Convert:

```bash
clickhouse-keeper-converter \
  --zookeeper-logs-dir /var/lib/zookeeper/version-2 \
  --zookeeper-snapshots-dir /var/lib/zookeeper/version-2 \
  --output-dir /path/to/clickhouse/keeper/snapshots
```

5. Copy the snapshot to ALL Keeper nodes before starting any — "The snapshot must be present on
   every node before any node starts", otherwise an empty leader may be elected.
6. Update `<zookeeper>` in ClickHouse configs to the Keeper hosts/ports.
7. Start Keeper on all nodes, restart ClickHouse, compare metrics against baseline, resume
   ingestion and background tasks.

Converter supports one-to-one conversion only; consolidating multiple ZooKeeper clusters requires
converting each separately, deserializing snapshots sequentially, recalculating `numChildren`, and
merging output manually. ACLs: fully encrypted/unencrypted clusters convert directly; partially
encrypted requires a super-admin account, `setAcl -R` to clear, convert, re-enable.

## 13. Recovery after quorum loss

1. Pick the single node with the most up-to-date state as the new leader.
2. Back up its `log_storage_path` and `snapshot_storage_path`.
3. Reconfigure the cluster on all desired nodes.
4. Enter recovery mode: 4LW `rcvr` or start with `--force-recovery`.
5. Start new nodes one by one, verifying `mntr` returns `follower` on each.
6. Once quorum is reached the leader returns to normal; verify `mntr` returns `leader`.

Warning: "Make sure that the failed nodes can't connect to the cluster again. Don't start any of
the new nodes until it's specified in the steps."

## 14. Sizing and placement guidance

- "We strongly recommend using dedicated hosts for ClickHouse Keeper in production" — or at
  minimum separate disks, "because ZooKeeper/Keeper are very sensitive for disk latency and
  ClickHouse may utilize all available system resources." Colocation is fine for tests.
- "4GB RAM is generally enough for each Keeper server until your ClickHouse Servers grow large."
- If using ZooKeeper instead: version 3.4.9+ (tips page), OpenJDK 11+, don't modify
  `minSessionTimeout`.

Sources: https://clickhouse.com/docs/guides/oss/deployment-and-scaling/keeper/index ·
https://clickhouse.com/docs/guides/sre/keeper/clickhouse-keeper ·
https://clickhouse.com/docs/operations/utilities/clickhouse-keeper-client ·
https://clickhouse.com/docs/operations/system-tables/zookeeper ·
https://clickhouse.com/docs/reference/settings/server-settings/settings/zookeeper ·
https://clickhouse.com/docs/guides/oss/deployment-and-scaling/keeper/ssl-zookeeper ·
https://clickhouse.com/docs/guides/oss/best-practices/tips
