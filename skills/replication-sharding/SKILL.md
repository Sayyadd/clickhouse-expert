---
name: replication-sharding
description: ClickHouse replication and sharding - ReplicatedMergeTree tables with {shard}/{replica} macros, ClickHouse Keeper setup and raft_configuration, remote_servers cluster XML (1S2R/2S1R/2S2R), internal_replication semantics, Distributed table engine and sharding keys, ON CLUSTER distributed DDL, quorum inserts and read-your-writes consistency, replica recovery (SYSTEM RESTORE REPLICA, force_restore_data), converting MergeTree to Replicated, ZooKeeper migration, parallel replicas, load_balancing, and monitoring via system.replicas. Use when setting up a cluster, creating replicated or Distributed tables, debugging read-only replicas or replication lag, configuring Keeper, or scaling shards/replicas.
---

# ClickHouse Replication and Sharding

This skill covers building and operating multi-node ClickHouse: table-level replication with
`ReplicatedMergeTree` coordinated by ClickHouse Keeper, horizontal sharding fronted by the
`Distributed` engine, cluster definitions in `remote_servers`, distributed DDL (`ON CLUSTER`),
consistency controls (dedup windows, quorum inserts, sequential consistency), replica recovery,
and scaling. Replication works at the level of an individual table, not the server; each shard
has its own independent replication; the model is asynchronous multi-master (INSERT/ALTER can be
sent to any replica, then copied to others).

## Decision guides

### Topology

| Topology | Nodes | Survives node loss? | Notes |
|---|---|---|---|
| Single node | 1 (+0 Keeper) | No | No Keeper needed unless using Replicated tables |
| 1 shard, 2 replicas (`cluster_1S_2R`) | 2 CH + 3 Keeper | Yes (1 node) | HA without sharding |
| 2 shards, 1 replica (`cluster_2S_1R`) | 2 CH + 3 Keeper | No — "losing one of the hosts renders us unable to serve queries" | Scale-out without HA |
| 2 shards, 2 replicas (`cluster_2S_2R`) | 4 CH + 3 Keeper | Yes (1 node; 2 simultaneous may cause unavailability) | Recommended production layout; storage doubles |

Docs guidance: shard when "the data is too large for a single server or a single server is too
slow"; scale vertically before horizontally. Keeper: odd node count, 3 dedicated nodes in all
official examples.

### Key rules

- Local tables are `Replicated*MergeTree` → set `<internal_replication>true</internal_replication>`
  on the shard. `true` = Distributed writes to one healthy replica and the engine replicates;
  `false` (default) = Distributed writes to all replicas itself — "less reliable than replicated
  table engines".
- Heavy ingestion → insert directly into shard-local tables ("maximum flexibility and optimal
  performance"). Inserting into the Distributed table requires a `sharding_key` (unless one shard)
  and is asynchronous by default.
- `ON CLUSTER` DDL requires macros in Replicated engine args — explicit zk-path literals break it.
- Batch inserts: no more than ~one INSERT per second per table; each inserted block writes ~10
  znodes to Keeper.

## Core patterns

### Server prerequisites (every ClickHouse node)

```xml
<zookeeper>
    <node><host>clickhouse-keeper-01</host><port>9181</port></node>
    <node><host>clickhouse-keeper-02</host><port>9181</port></node>
    <node><host>clickhouse-keeper-03</host><port>9181</port></node>
</zookeeper>

<macros>
    <shard>01</shard>       <!-- unique per shard -->
    <replica>01</replica>   <!-- unique within the shard -->
</macros>
```

If Keeper/ZooKeeper is not configured, replicated tables cannot be created and existing ones are
read-only. Full Keeper server config, ports, and 4LW commands: see references.

### Creating a replicated table

```sql
CREATE TABLE table_name
(
    EventDate DateTime,
    CounterID UInt32,
    UserID UInt32,
    ver UInt16
)
ENGINE = ReplicatedReplacingMergeTree('/clickhouse/tables/{layer}-{shard}/table_name', '{replica}', ver)
PARTITION BY toYYYYMM(EventDate)
ORDER BY (CounterID, EventDate, intHash32(UserID))
SAMPLE BY intHash32(UserID);
```

Parameters: `zoo_path` (path to the table in Keeper — unique per replicated table, different per
shard; `/clickhouse/tables/` is the recommended prefix), `replica_name` (unique within the shard),
then engine-specific params (e.g. `ver`). All `Replicated*` variants exist: MergeTree, Replacing,
Summing, Aggregating, Collapsing, VersionedCollapsing, Graphite, Coalescing.

Built-in substitutions `{database}` and `{table}` expand to database/table name, `{uuid}` to table
UUID: `'/clickhouse/tables/{shard}/{database}/{table}'`. To avoid path-reuse GC delays the Keeper
guide recommends `'/clickhouse/tables/{shard}/db/{uuid}'`.

Argument-less form via server settings:

```xml
<default_replica_path>/clickhouse/tables/{shard}/{database}/{table}</default_replica_path>
<default_replica_name>{replica}</default_replica_name>
```

```sql
CREATE TABLE table_name (x UInt32) ENGINE = ReplicatedMergeTree ORDER BY x;
```

Note: the shipped default for `default_replica_path` is docs-conflicted
(`/clickhouse/tables/{uuid}/{shard}` on the server-settings index vs
`/clickhouse/tables/{shard}/{database}/{table}` in the replication-page example) — check
`SELECT value FROM system.server_settings WHERE name = 'default_replica_path'` on your version.

ClickHouse Cloud: do NOT use `ReplicatedMergeTree` or replication arguments — create plain
`MergeTree` tables; the platform rewrites them to `SharedMergeTree`.

### Adding / removing replicas

- Run the same `CREATE TABLE` on the new server — it adds a replica and syncs data from existing
  replicas automatically.
- `DROP TABLE` deletes only the replica on the server where it runs.
- Remove a dead remote replica's metadata: `SYSTEM DROP REPLICA 'replica_name' FROM TABLE db.table;`
  (cannot drop the local replica — use `DROP TABLE`; removes no data from disk).

### Cluster definition + Distributed table

```xml
<remote_servers>
    <cluster_1S_2R>
        <shard>
            <internal_replication>true</internal_replication>
            <replica><host>clickhouse-01</host><port>9000</port></replica>
            <replica><host>clickhouse-02</host><port>9000</port></replica>
        </shard>
    </cluster_1S_2R>
</remote_servers>
```

```sql
CREATE TABLE uk.uk_price_paid_distributed ON CLUSTER cluster_2S_2R
ENGINE = Distributed('cluster_2S_2R', 'uk', 'uk_price_paid_local', rand());
```

`ENGINE = Distributed(cluster, database, table[, sharding_key[, policy_name]])`. The sharding key
is any integer-returning expression (`rand()`, `intHash64(UserID)`); rows route by
`hash % total_weight`. SELECTs fan out to all shards (one replica per shard, chosen by
`load_balancing`, default `random`); INSERTs into the Distributed table are written to local disk
first and sent in background — use `distributed_foreground_insert = 1` for synchronous sends, and
`SYSTEM FLUSH DISTRIBUTED db.table` to force delivery. Monitor pending sends in
`system.distribution_queue` (`data_files`, `error_count`, `last_exception`, `is_blocked`).

Verify the cluster: `SELECT cluster, shard_num, replica_num, host_name, port FROM system.clusters;`

### Distributed DDL (ON CLUSTER)

```sql
CREATE DATABASE IF NOT EXISTS uk ON CLUSTER cluster_2S_2R;
```

Requirements: identical cluster definition on every host; all hosts connected to Keeper. Queries
eventually execute on every host even if some are down; per-host ordering is guaranteed. The
initiator waits up to `distributed_ddl_task_timeout` (default 180 s; 0 = async, negative =
infinite) and returns per-host statuses; behavior on timeout is controlled by
`distributed_ddl_output_mode` (default `throw`; `none_only_active` skips inactive replicas).
Inspect the queue: `SELECT * FROM system.distributed_ddl_queue WHERE cluster = 'x' FORMAT Vertical`.
The DDL queue lives at `distributed_ddl.path` (default `/clickhouse/task_queue/ddl/`).

Alternative: the `Replicated` database engine replicates DDL automatically:
`CREATE DATABASE r ENGINE = Replicated('zoo_path', 'shard_name', 'replica_name')` — new replicas
create tables by themselves; partition ops (FREEZE/ATTACH/FETCH/DROP) stay local. See references.

### Deduplication and quorum inserts

Insert blocks are atomic (up to `max_insert_block_size` = 1048576 rows) and deduplicated: an
identical block (same rows, same order) is written once regardless of target replica — INSERTs are
idempotent and safe to retry. MergeTree-level windows: `replicated_deduplication_window` (10000
recent inserts), `replicated_deduplication_window_seconds` (3600). `insert_deduplicate` (default 1)
and `insert_deduplication_token` control it per insert.

By default INSERT waits for confirmation from only one replica. For stronger durability:

```sql
INSERT INTO t SETTINGS insert_quorum = 2 VALUES (...);
-- or insert_quorum = 'auto'  (majority = number_of_replicas/2 + 1)
```

`insert_quorum` < 2 disables quorum; on `insert_quorum_timeout` (default 600000 ms) expiry the
insert throws and must be retried; data is deleted from all replicas if quorum isn't met.
`insert_quorum_parallel` (default 1) allows concurrent quorum inserts. The transactional guide:
"either insert_quorum into different AZ or fsync should be enabled to ensure durable inserts".

### Read-your-own-writes

1. Preferred: same session / sticky native-protocol connection to the replica you wrote to.
2. From another replica: `SYSTEM SYNC REPLICA db.table LIGHTWEIGHT` before reading.
3. `SELECT ... SETTINGS select_sequential_consistency = 1` — reads only acknowledged data
   (type/default not confirmed in docs — verify with
   `SELECT value, description FROM system.settings WHERE name = 'select_sequential_consistency'`).

Options 2 and 3 increase Keeper load. For distributed reads, lagging replicas are excluded by
`max_replica_delay_for_distributed_queries` (default 300 s; companion setting
`fallback_to_stale_replicas_for_distributed_queries`).

### Monitoring replication health

```sql
SELECT database, table, is_readonly, is_session_expired, absolute_delay,
       queue_size, inserts_in_queue, merges_in_queue, log_max_index, log_pointer,
       total_replicas, active_replicas, zookeeper_exception
FROM system.replicas
WHERE is_readonly OR absolute_delay > 30 OR queue_size > 100;
```

Documented problem indicators: large `inserts_in_queue`; `log_pointer` much smaller than
`log_max_index`; `is_readonly = 1` (connection/session problems); growing `absolute_delay`;
`last_queue_update_exception` set. Per-task detail in `system.replication_queue` (`type`,
`num_tries`, `last_exception`, `postpone_reason`). Cluster-wide lag: asynchronous metrics
`ReplicasMaxAbsoluteDelay`, `ReplicasMaxQueueSize`; HTTP `/replicas_status` returns 503 on lag.

### Recovery

Read-only replica (Keeper metadata lost but data present):

```sql
SYSTEM RESTART REPLICA db.table;   -- reinitializes the Keeper session, compares state
SYSTEM RESTORE REPLICA db.table;   -- recreates Keeper metadata; readonly tables only
```

`SYSTEM RESTORE REPLICA` moves parts in all states to `detached/` first, then re-attaches parts
that were committed before the loss.

Forced recovery when local data differs too much (server refuses to start):

```bash
sudo -u clickhouse touch /var/lib/clickhouse/flags/force_restore_data
```

then restart — the server deletes the flag and syncs from replicas. Broken/unrecognized parts are
moved to `detached/` (never auto-deleted); missing parts are copied from replicas.

Complete data loss on a node: 1) install ClickHouse with correct macros; 2) manually copy any
unreplicated tables' data from a replica; 3) copy table definitions from
`/var/lib/clickhouse/metadata/` on a replica (or `ATTACH TABLE`); 4) create the
`force_restore_data` flag and start — data downloads from replicas (no bandwidth limit during
recovery). Alternative: delete `/path_to_table/replica_name` from Keeper and re-create the replica.

### Converting MergeTree ⇄ ReplicatedMergeTree

- `ATTACH TABLE ... AS REPLICATED` on a detached MergeTree table, or create an empty
  `convert_to_replicated` file in the table's data directory (find it via
  `SELECT data_paths FROM system.tables WHERE table = '...' AND database = '...'`) — the table
  loads as replicated on next restart, using `default_replica_path`/`default_replica_name`.
  On other replicas, create the table with the explicit path
  (`SELECT zookeeper_path FROM system.replicas WHERE table = '...'`).
- Reverse: `ATTACH TABLE ... AS NOT REPLICATED`.

### Scaling and resharding

Adding a shard: extend `remote_servers`; "new shards can be added without migrating existing
data—simply assign heavier weights" (`<weight>` per shard, distribution proportional to weight).
There is NO automatic resharding. Four documented approaches, in preference order:
1. Adjust Distributed shard weights (biases new writes; does not move existing data).
2. Manually steer writes to the new shard until balanced.
3. Detach partitions, relocate them to the new shard's node, reattach.
4. `INSERT ... SELECT` export (slow at scale; last resort).

### Parallel replicas (experimental)

Distribute one query's granule-level work across replicas without sharding:
`SET enable_parallel_replicas = 2, max_parallel_replicas = 2, cluster_for_parallel_replicas = 'default'`.
`enable_parallel_replicas` (alias of `allow_experimental_parallel_reading_from_replicas`, default 0;
1 = silently disable on failure, 2 = throw). Requires the analyzer (`enable_analyzer`). Documented
limitations: disabled with `FINAL`, incompatible with projections, overhead dominates on small
queries (mitigate with `parallel_replicas_min_number_of_rows_per_replica`), complex
queries/high-cardinality aggregation may slow down. Full setting list in references.

## Common pitfalls

1. Explicit zk-path literals instead of macros → `ON CLUSTER` DDL impossible.
2. Renaming a table whose zk path uses `{database}`/`{table}` → macros expand to a nonexistent
   Keeper path → table goes read-only. The Keeper path can never change.
3. `internal_replication` left `false` with Replicated tables → double writes via Distributed.
4. Frequent small inserts → Keeper overload and TOO_MANY_PARTS; batch to ~1 INSERT/s.
5. Replicas go read-only whenever Keeper is unreachable; INSERTs then throw.
6. Mixed ZooKeeper/Keeper clusters are impossible (incompatible interserver protocol); migrate
   with `clickhouse-keeper-converter` (see references).
7. Keeper: never shuffle/reuse `server_id`↔hostname mappings; prefer hostnames over IPs; odd node
   count on dedicated hosts.
8. `optimize_skip_unused_shards` assumes data really is distributed by the sharding key —
   otherwise wrong results.
9. `GLOBAL IN`/`GLOBAL JOIN` ships a temp table from the initiator to every shard — use
   `DISTINCT`, keep it small, prefer colocating by join key. Plain `IN`/`JOIN` subqueries run
   per-shard against local tables and are only correct if the key is colocated.
10. `cluster()`/`clusterAllReplicas()` re-establish connections per request — debugging only;
    use a Distributed table for production paths.
11. `SYSTEM RESTORE REPLICA` works only on readonly tables and detaches all parts first.
12. `select_sequential_consistency`/`SYSTEM SYNC REPLICA` add Keeper load — prefer sticky sessions.

For backups of replicated tables, use the `clickhouse-expert:backup-restore` skill. For
merge/fetch pool tuning depth, use the `clickhouse-expert:performance-tuning` skill. For Keeper
ACL/digest security, use the `clickhouse-expert:security-access` skill.

## When to read the references

- Read `references/keeper-reference.md` for full ClickHouse Keeper configuration
  (keeper_server, coordination_settings defaults, raft_configuration, ports, feature flags),
  4LW commands, clickhouse-keeper-client, system.zookeeper, ZooKeeper migration, and
  quorum-loss recovery.
- Read `references/cluster-topologies.md` for complete remote_servers XML for 1S2R/2S1R/2S2R,
  per-replica parameters, macros per node, end-to-end DDL, cluster discovery, and the
  Replicated database engine.
- Read `references/distributed-settings.md` for Distributed engine per-table SETTINGS,
  session-level distributed_* settings with defaults, load_balancing values, GLOBAL IN/JOIN,
  parallel-replicas settings, and distributed DDL settings/output modes.

## Sources

- https://clickhouse.com/docs/engines/table-engines/mergetree-family/replication
- https://clickhouse.com/docs/engines/table-engines/special/distributed
- https://clickhouse.com/docs/guides/oss/deployment-and-scaling/keeper/index
- https://clickhouse.com/docs/guides/oss/deployment-and-scaling/examples/1-shard-2-replicas
- https://clickhouse.com/docs/guides/oss/deployment-and-scaling/examples/2-shards-2-replicas
- https://clickhouse.com/docs/guides/oss/deployment-and-scaling/scaling-clusters
- https://clickhouse.com/docs/architecture/horizontal-scaling
- https://clickhouse.com/docs/architecture/cluster-deployment
- https://clickhouse.com/docs/sql-reference/distributed-ddl
- https://clickhouse.com/docs/engines/database-engines/replicated
- https://clickhouse.com/docs/reference/statements/system
- https://clickhouse.com/docs/operations/system-tables/replicas
- https://clickhouse.com/docs/operations/system-tables/replication_queue
- https://clickhouse.com/docs/operations/system-tables/distribution_queue
- https://clickhouse.com/docs/operations/system-tables/clusters
- https://clickhouse.com/docs/deployment-guides/parallel-replicas
- https://clickhouse.com/docs/knowledgebase/read_consistency
- https://clickhouse.com/docs/guides/developer/transactional
- https://clickhouse.com/docs/reference/settings/session-settings/insert-quorum
- https://clickhouse.com/docs/reference/settings/session-settings/load-balancing
- https://clickhouse.com/docs/operations/settings/merge-tree-settings
- https://clickhouse.com/docs/sql-reference/operators/in
