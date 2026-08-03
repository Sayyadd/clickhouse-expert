# Cluster Topologies — remote_servers XML and End-to-End Examples

Contents:
1. remote_servers full grammar and per-replica parameters
2. internal_replication semantics
3. 1 shard, 2 replicas (cluster_1S_2R)
4. 2 shards, 1 replica (cluster_2S_1R)
5. 2 shards, 2 replicas (cluster_2S_2R) — end-to-end
6. system.clusters introspection
7. Cluster discovery (experimental)
8. Replicated database engine

## 1. remote_servers full grammar

Full example from the Distributed engine page (all documented elements):

```xml
<remote_servers>
    <logs>
        <!-- <secret></secret> -->
        <!-- <allow_distributed_ddl_queries>true</allow_distributed_ddl_queries> -->
        <shard>
            <weight>1</weight>
            <name>shard_01</name>
            <internal_replication>false</internal_replication>
            <replica>
                <priority>1</priority>
                <host>example01-01-1</host>
                <port>9000</port>
            </replica>
            <replica>
                <host>example01-01-2</host>
                <port>9000</port>
            </replica>
        </shard>
    </logs>
</remote_servers>
```

Per-replica parameters:

| Parameter | Description | Default |
|---|---|---|
| `host` | Domain, IPv4, or IPv6 address | — |
| `port` | Native TCP port (typically 9000) | — |
| `user` | Username for the remote connection | `default` |
| `password` | Password | `''` |
| `secure` | SSL/TLS connection (port 9440 typical) | `false` |
| `compression` | Data compression | `true` |
| `priority` | Lower = higher priority for replica selection | `1` |
| `bind_host` | Source address for the outgoing connection (IPv4 only) | — |

Shard-level: `weight` (write distribution proportion, default 1 — weights 1 and 2 send 1/3 and
2/3 of rows), `name`, `internal_replication`. Cluster-level: `secret`,
`allow_distributed_ddl_queries`.

## 2. internal_replication semantics

- `true` — "the engine selects the first healthy replica and writes to it; replicated table
  engines handle replication automatically." Data is written to just one replica.
- `false` (default) — the Distributed table writes to all replicas itself, which "lacks
  consistency guarantees" and is "less reliable than replicated table engines."
- Rule: shard's local tables are `Replicated*MergeTree` → set `true` (all official examples
  with ReplicatedMergeTree do). Single-replica shards may leave the default.

## 3. 1 shard, 2 replicas (cluster_1S_2R)

2 ClickHouse nodes + 3 Keeper nodes. Server `config.d/config.xml` (node 1; node 2 changes
`display_name` and `<replica>` to `02`):

```xml
<clickhouse replace="true">
    <display_name>cluster_1S_2R node 1</display_name>
    <listen_host>0.0.0.0</listen_host>
    <http_port>8123</http_port>
    <tcp_port>9000</tcp_port>

    <remote_servers>
        <cluster_1S_2R>
            <shard>
                <internal_replication>true</internal_replication>
                <replica>
                    <host>clickhouse-01</host>
                    <port>9000</port>
                </replica>
                <replica>
                    <host>clickhouse-02</host>
                    <port>9000</port>
                </replica>
            </shard>
        </cluster_1S_2R>
    </remote_servers>

    <zookeeper>
        <node><host>clickhouse-keeper-01</host><port>9181</port></node>
        <node><host>clickhouse-keeper-02</host><port>9181</port></node>
        <node><host>clickhouse-keeper-03</host><port>9181</port></node>
    </zookeeper>

    <macros>
        <shard>01</shard>
        <replica>01</replica>
        <cluster>cluster_1S_2R</cluster>
    </macros>
</clickhouse>
```

DDL (relies on `default_replica_path`/`default_replica_name` for the bare engine form):

```sql
CREATE DATABASE IF NOT EXISTS uk ON CLUSTER cluster_1S_2R;

CREATE TABLE IF NOT EXISTS uk.uk_price_paid_local
ON CLUSTER cluster_1S_2R
(
    price UInt32,
    date Date,
    postcode1 LowCardinality(String),
    postcode2 LowCardinality(String),
    type Enum8('terraced' = 1, 'semi-detached' = 2, 'detached' = 3, 'flat' = 4, 'other' = 0),
    is_new UInt8,
    duration Enum8('freehold' = 1, 'leasehold' = 2, 'unknown' = 0),
    addr1 String,
    addr2 String,
    street LowCardinality(String),
    locality LowCardinality(String),
    town LowCardinality(String),
    district LowCardinality(String),
    county LowCardinality(String)
)
ENGINE = ReplicatedMergeTree
ORDER BY (postcode1, postcode2, addr1, addr2);
```

Failure behavior: the surviving replica serves reads and writes; on recovery the offline node
automatically syncs missing data.

## 4. 2 shards, 1 replica (cluster_2S_1R)

```xml
<remote_servers>
    <cluster_2S_1R>
        <shard>
            <replica><host>clickhouse-01</host><port>9000</port></replica>
        </shard>
        <shard>
            <replica><host>clickhouse-02</host><port>9000</port></replica>
        </shard>
    </cluster_2S_1R>
</remote_servers>
```

Macros: node 1 `<shard>01</shard><replica>01</replica>`, node 2 `<shard>02</shard>`.
`internal_replication` left at default (one replica per shard). Local tables can be plain
MergeTree here:

```sql
CREATE TABLE IF NOT EXISTS uk.uk_price_paid_local
ON CLUSTER cluster_2S_1R
(price UInt32, date Date, postcode1 String)
ENGINE = MergeTree
ORDER BY (postcode1);

CREATE TABLE IF NOT EXISTS uk.uk_price_paid_distributed
ON CLUSTER cluster_2S_1R
ENGINE = Distributed('cluster_2S_1R', 'uk', 'uk_price_paid_local', rand());
```

Trade-off: distributes data and halves per-node storage, but "losing one of the hosts renders us
unable to serve queries."

## 5. 2 shards, 2 replicas (cluster_2S_2R) — end-to-end

4 ClickHouse nodes + 3 Keeper. Shard 1 = clickhouse-01/clickhouse-03; shard 2 =
clickhouse-02/clickhouse-04.

```xml
<remote_servers>
    <cluster_2S_2R>
        <shard>
            <internal_replication>true</internal_replication>
            <replica><host>clickhouse-01</host><port>9000</port></replica>
            <replica><host>clickhouse-03</host><port>9000</port></replica>
        </shard>
        <shard>
            <internal_replication>true</internal_replication>
            <replica><host>clickhouse-02</host><port>9000</port></replica>
            <replica><host>clickhouse-04</host><port>9000</port></replica>
        </shard>
    </cluster_2S_2R>
</remote_servers>
```

Macros per node: node1 shard 01/replica 01, node3 shard 01/replica 02, node2 shard 02/replica 01,
node4 shard 02/replica 02. Every node carries the same `<zookeeper>` client section (3 Keeper
hosts on 9181).

```sql
CREATE DATABASE IF NOT EXISTS uk ON CLUSTER cluster_2S_2R;

CREATE TABLE IF NOT EXISTS uk.uk_price_paid_local
ON CLUSTER cluster_2S_2R
( /* same columns as the 1S_2R example */ )
ENGINE = ReplicatedMergeTree('/clickhouse/tables/{database}/{table}/{shard}', '{replica}')
ORDER BY (postcode1, postcode2, addr1, addr2);

CREATE TABLE IF NOT EXISTS uk.uk_price_paid_distributed
ON CLUSTER cluster_2S_2R
ENGINE = Distributed('cluster_2S_2R', 'uk', 'uk_price_paid_local', rand());

INSERT INTO uk.uk_price_paid_distributed SELECT ...;
```

Documented trade-offs: data distribution reduces per-node load; parallel query execution improves
performance; survives single-node failure. Downsides: storage requirement doubles; simultaneous
loss of two nodes may cause unavailability depending on distribution.

Load-balancing profile used by the cluster-deployment guide:

```xml
<profiles>
    <default>
        <load_balancing>in_order</load_balancing>
    </default>
</profiles>
```

## 6. system.clusters introspection

```sql
SELECT cluster, shard_num, replica_num, host_name, port FROM system.clusters;
```

Key columns: `cluster`, `shard_num` (from 1), `shard_weight`, `internal_replication`,
`replica_num` (from 1), `host_name`, `host_address` (from DNS), `port`, `is_local`, `user`,
`default_database`, `errors_count`, `slowdowns_count` (hedged-request replica changes),
`estimated_recovery_time` (seconds until the error count is zeroed), `database_shard_name`,
`database_replica_name`, `is_active` (Nullable: 1 online / 0 offline / NULL unknown),
`replication_lag` (for Replicated database replicas), `recovery_time` (ms).

## 7. Cluster discovery (experimental)

Nodes register themselves under a Keeper path instead of static enumeration:

```xml
<clickhouse>
    <allow_experimental_cluster_discovery>1</allow_experimental_cluster_discovery>
</clickhouse>
```

```xml
<remote_servers>
    <cluster_name>
        <discovery>
            <path>/clickhouse/discovery/cluster_name</path>
            <!-- Optional: <user>user1</user> <password>pass123</password> -->
            <!-- Optional: <secret>secret123</secret> -->
            <shard>1</shard>       <!-- optional shard assignment -->
            <!-- <observer/>          discover without registering -->
        </discovery>
    </cluster_name>
</remote_servers>
```

Multi-cluster discovery uses `<multicluster_root_path>` with `<observer/>`; "You can't use both
`<path>` and `<multicluster_root_path>` in the same `remote_servers` subtree."

## 8. Replicated database engine

```sql
CREATE DATABASE testdb ENGINE = Replicated('zoo_path', 'shard_name', 'replica_name');
-- e.g.
CREATE DATABASE r ENGINE = Replicated('some/path/r', 'shard1', 'replica1');   -- node1
CREATE DATABASE r ENGINE = Replicated('some/path/r', 'shard1', 'other_replica'); -- node2
CREATE DATABASE r ENGINE = Replicated('some/path/r', 'other_shard', '{replica}'); -- node3
```

- Same `zoo_path` = same database; replicas grouped into shards by `shard_name`; `replica_name`
  unique within a shard. Parameters optional (defaults apply); `{uuid}` in `zoo_path` requires an
  explicit UUID or `ON CLUSTER`.
- DDL: initiator executes first; other hosts retry automatically until done, within
  `distributed_ddl_task_timeout`. Set `distributed_ddl_output_mode = 'null_status_on_timeout'` to
  avoid exceptions when replicas lag.
- `system.clusters` automatically reflects all database replicas and can power Distributed tables.
- New replicas create tables by themselves; a badly lagged replica moves stale tables to a
  non-replicated database and recreates missing ones.
- Partition operations (`FREEZE`, `ATTACH`, `FETCH`, `DROP`) execute locally only; only
  `ReplicatedMergeTree` tables replicate data.
- "There can't be multiple replicas of the same replicated database" on one server.

Related SYSTEM statements:

```sql
SYSTEM SYNC DATABASE REPLICA replicated_database_name;      -- wait for DDL queue to apply
SYSTEM RESTORE DATABASE REPLICA repl_db [ON CLUSTER cluster]; -- data exists, ZK metadata lost
SYSTEM DROP DATABASE REPLICA 'replica_name' [FROM SHARD 'shard'] FROM DATABASE db;
```

Session settings (selected): `database_replicated_allow_explicit_uuid` (default 0),
`database_replicated_allow_heavy_create` (0 — CREATE AS SELECT/POPULATE can block the DDL queue),
`database_replicated_allow_only_replicated_engine` (0; Cloud 1),
`database_replicated_allow_replicated_engine_arguments` (0),
`database_replicated_always_detach_permanently` (0),
`database_replicated_initial_query_timeout_sec` (300).

Sources: https://clickhouse.com/docs/engines/table-engines/special/distributed ·
https://clickhouse.com/docs/guides/oss/deployment-and-scaling/examples/1-shard-2-replicas ·
https://clickhouse.com/docs/guides/oss/deployment-and-scaling/examples/2-shards-2-replicas ·
https://clickhouse.com/docs/architecture/horizontal-scaling ·
https://clickhouse.com/docs/architecture/cluster-deployment ·
https://clickhouse.com/docs/guides/oss/deployment-and-scaling/cluster-discovery ·
https://clickhouse.com/docs/engines/database-engines/replicated ·
https://clickhouse.com/docs/operations/system-tables/clusters
