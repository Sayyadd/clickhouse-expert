# Partition operations — full reference

Contents:
1. Partition expression syntax
2. Operation summary table
3. Detach / Drop / Forget
4. Attach / Replace / Move / Fetch
5. Freeze / Unfreeze (local backups)
6. Clear / Update / Delete / Rewrite within partitions
7. TRUNCATE and DROP statements
8. Inspecting partitions and parts

## 1. Partition expression syntax

Five ways to specify the target in `ALTER TABLE ... PARTITION` commands:

1. Partition value from `system.parts.partition`: `PARTITION 201901`
2. The `ALL` keyword (only for `DROP` / `DETACH` / `ATTACH` / `ATTACH ... FROM`): `PARTITION ALL`
3. Tuple matching the partitioning key expression: `PARTITION tuple(toYYYYMM(toDate('2019-01-25')))`
4. Partition ID string: `PARTITION ID '201901'`
5. Part name (for `ATTACH PART` / `DROP DETACHED PART`), from `system.detached_parts`: `PART '201901_1_1_0'`

Quoting: string values need quotes; `Date` and `Int*` values do not.

## 2. Operation summary table

| Command | Syntax |
|---|---|
| Detach | `ALTER TABLE t [ON CLUSTER c] DETACH PARTITION\|PART partition_expr` |
| Drop | `ALTER TABLE t [ON CLUSTER c] DROP PARTITION\|PART partition_expr` |
| Drop detached | `ALTER TABLE t [ON CLUSTER c] DROP DETACHED PARTITION\|PART ALL\|partition_expr` |
| Forget | `ALTER TABLE t FORGET PARTITION partition_expr` |
| Attach | `ALTER TABLE t ATTACH PARTITION\|PART partition_expr` |
| Attach from | `ALTER TABLE t2 [ON CLUSTER c] ATTACH PARTITION partition_expr FROM t1` |
| Replace | `ALTER TABLE t2 [ON CLUSTER c] REPLACE PARTITION partition_expr FROM t1` |
| Move to table | `ALTER TABLE t_source [ON CLUSTER c] MOVE PARTITION partition_expr TO TABLE t_dest` |
| Fetch | `ALTER TABLE t [ON CLUSTER c] FETCH PARTITION\|PART partition_expr FROM 'path-in-zookeeper'` |
| Clear column | `ALTER TABLE t [ON CLUSTER c] CLEAR COLUMN column_name IN PARTITION partition_expr` |
| Clear index | `ALTER TABLE t [ON CLUSTER c] CLEAR INDEX index_name IN PARTITION partition_expr` |
| Freeze | `ALTER TABLE t [ON CLUSTER c] FREEZE [PARTITION partition_expr] [WITH NAME 'backup_name']` |
| Unfreeze | `ALTER TABLE t [ON CLUSTER c] UNFREEZE [PARTITION 'part_expr'] WITH NAME 'backup_name'` |
| Move to disk/volume | `ALTER TABLE t [ON CLUSTER c] MOVE PARTITION\|PART partition_expr TO DISK\|VOLUME 'disk_name'` |
| Update in partition | `ALTER TABLE [db.]t [ON CLUSTER c] UPDATE col = expr [IN PARTITION partition_expr] WHERE filter_expr` |
| Delete in partition | `ALTER TABLE [db.]t [ON CLUSTER c] DELETE [IN PARTITION partition_expr] WHERE filter_expr` |
| Rewrite parts | `ALTER TABLE mt REWRITE PARTS [IN PARTITION partition_expr]` |

## 3. Detach / Drop / Forget

- `DETACH PARTITION|PART` — "Moves all data for the specified partition to the `detached` directory." The server ignores detached data until `ATTACH`. Replicated across all replicas; only leaders can execute.
- `DROP PARTITION|PART` — permanently removes: "tags the partition as inactive and deletes data completely, approximately in 10 minutes." Replicated deletion. This is the cheap bulk delete — a metadata/file operation instead of row rewrites.
- `DROP DETACHED PARTITION|PART ALL|expr` — removes parts from the `detached` directory.
- `FORGET PARTITION` — "Removes all metadata about an empty partition from ZooKeeper." Empty partitions only.
- The `detached` directory also collects corrupted parts; manual filesystem changes are inadvisable on a running server and impossible for replicated tables.

## 4. Attach / Replace / Move / Fetch

- `ATTACH PARTITION|PART` — "Adds data to the table from the `detached` directory." Replicates across servers with integrity checks.
- `ATTACH PARTITION ... FROM t1` — copies a partition t1 → t2, keeping t1's data. Requires matching structure, partition key, order key, and storage policy.
- `REPLACE PARTITION ... FROM t1` — copies and replaces the destination's existing partition; **atomic**. Useful for atomic-swap rebuild workflows.
- `MOVE PARTITION ... TO TABLE t_dest` — moves data between tables, deleting from the source.
- `FETCH PARTITION|PART ... FROM 'path-in-zookeeper'` — downloads a partition from another server (replicated tables only) into `detached`; follow with `ATTACH`.
- `MOVE PARTITION|PART ... TO DISK|VOLUME 'name'` — relocates data across storage tiers. **Not replicated** — replicas may have different storage policies.

## 5. Freeze / Unfreeze (local backups)

```sql
ALTER TABLE t [ON CLUSTER c] FREEZE [PARTITION partition_expr] [WITH NAME 'backup_name'];
ALTER TABLE t [ON CLUSTER c] UNFREEZE [PARTITION 'part_expr'] WITH NAME 'backup_name';
```

- `FREEZE` "creates a local backup of a specified partition" using hardlinks placed under `/var/lib/clickhouse/shadow/N/...`. Note: hardlinks don't span disks, so freeze output stays on the original disk.
- Documented restore flow: (1) create the table if missing from the `.sql` file (replace `ATTACH` with `CREATE`), (2) copy the backup's `data/database/table/` contents into `/var/lib/clickhouse/data/database/table/detached/`, (3) run `ALTER TABLE t ATTACH PARTITION ...`.
- `UNFREEZE` removes the frozen copies.
- For `BACKUP`/`RESTORE` statements and remote backup targets, use the `clickhouse-expert:backup-restore` skill.

## 6. Clear / Update / Delete / Rewrite within partitions

```sql
ALTER TABLE t [ON CLUSTER c] CLEAR COLUMN column_name IN PARTITION partition_expr;  -- reset column to defaults
ALTER TABLE t [ON CLUSTER c] CLEAR INDEX index_name IN PARTITION partition_expr;    -- delete skip-index files
ALTER TABLE [db.]t UPDATE col = expr IN PARTITION partition_expr WHERE filter_expr; -- partition-scoped mutation
ALTER TABLE [db.]t DELETE IN PARTITION partition_expr WHERE filter_expr;            -- partition-scoped mutation
ALTER TABLE mt REWRITE PARTS;                       -- rewrite all parts from scratch
ALTER TABLE mt REWRITE PARTS IN PARTITION 2;        -- applying current table-level settings
```

Scoping mutations with `IN PARTITION` avoids scanning/rewriting parts in other partitions.

## 7. TRUNCATE and DROP statements

```sql
TRUNCATE TABLE [IF EXISTS] [db.]name [ON CLUSTER cluster] [SYNC]
TRUNCATE [ALL] TABLES FROM [IF EXISTS] db [LIKE | ILIKE | NOT LIKE '<pattern>'] [ON CLUSTER cluster]
TRUNCATE DATABASE [IF EXISTS] db [ON CLUSTER cluster]

DROP DATABASE [IF EXISTS] db [ON CLUSTER cluster] [SYNC]
DROP [TEMPORARY] TABLE [IF EXISTS] [IF EMPTY] [db1.]name_1[, ...] [ON CLUSTER cluster] [SYNC]
DROP VIEW [IF EXISTS] [db.]name [ON CLUSTER cluster] [SYNC]
```

- `SYNC` makes truncation synchronous across replicas / performs deletion without delay. `IF EMPTY` validates table emptiness (on the receiving replica only).
- TRUNCATE-unsupported engines: View, File, URL, Buffer, Null. "TRUNCATE DATABASE is not supported for Replicated databases. Instead, just DROP and CREATE the database."
- Waiting behavior follows `alter_sync` and `replication_wait_for_inactive_replica_timeout`.
- "By default, tables larger than 50 GB cannot be dropped without explicit configuration."

## 8. Inspecting partitions and parts

```sql
SELECT partition, name, active
FROM system.parts
WHERE table = 'visits';
```

- `active = 1` marks live parts; `0` marks parts already merged away (kept ~8 minutes, `old_parts_lifetime = 480`).
- Part name decomposition: `201901_1_9_2_11` = partition ID, min block, max block, merge level, mutation version (last component present only after a mutation).
- Detached parts: `system.detached_parts`. Part placement per disk: `SELECT name, disk_name FROM system.parts WHERE table = 'my_table' AND active = 1;`
