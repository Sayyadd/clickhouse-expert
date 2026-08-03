# Mutations — full reference

Contents:
1. Mutation mechanics
2. ALTER TABLE ... UPDATE
3. ALTER TABLE ... DELETE
4. Lightweight DELETE internals
5. Lightweight UPDATE (patch parts)
6. On-the-fly mutations
7. Synchronicity settings
8. system.mutations columns
9. KILL QUERY / KILL MUTATION
10. OPTIMIZE ... DEDUPLICATE

## 1. Mutation mechanics

- ALTER statements that modify table data (`UPDATE`, `DELETE`, `MATERIALIZE INDEX`, `MATERIALIZE PROJECTION`, `MATERIALIZE COLUMN`, `APPLY DELETED MASK`, `APPLY PATCHES`, `CLEAR STATISTIC`, `MATERIALIZE STATISTIC`) run through the **mutations** mechanism.
- Mutations are asynchronous background processes, similar to merges, that "produce new 'mutated' versions of parts." For MergeTree tables they work by **rewriting whole data parts**.
- No atomicity: parts are substituted as they finish; "A SELECT running during a mutation may read a mix of mutated and unmutated parts."
- Ordering: mutations are "totally ordered by their creation order" and partially ordered with INSERTs — data inserted before the mutation is mutated; data inserted after is not.
- "Mutations do not block inserts in any way."
- Irreversible: they "can't be rolled back once submitted and will continue to execute even after server restarts unless explicitly cancelled."
- Best-practice page: alternatives are ReplacingMergeTree/CollapsingMergeTree, lightweight deletes, and partition drops; apply mutations "with caution and sparingly."

## 2. ALTER TABLE ... UPDATE

```sql
ALTER TABLE [db.]table [ON CLUSTER cluster]
UPDATE column1 = expr1 [, ...] [IN PARTITION partition_id] WHERE filter_expr
```

- `filter_expr` must be `UInt8`; non-zero rows are updated. Values are cast to the column types with `CAST`.
- Multiple UPDATE commands may be comma-separated in one query.
- "Updating columns that are used in the calculation of the primary or the partition key is not supported."
- Asynchronous by default; see §7.

## 3. ALTER TABLE ... DELETE

```sql
ALTER TABLE [db.]table [ON CLUSTER cluster] DELETE [IN PARTITION partition_expr] WHERE filter_expr
```

- Rewrites **all data parts containing matching rows** — substantial write I/O; "Use it sparingly, as it can affect SELECT performance."
- Guarantees data leaves disk (unlike lightweight delete) — the documented choice for compliance-driven removal.
- Alternatives named by the docs: `DELETE FROM` ("considerably faster") for MergeTree; ReplacingMergeTree / CollapsingMergeTree for frequent deletions.

## 4. Lightweight DELETE internals

```sql
DELETE FROM [db.]table [ON CLUSTER cluster] [IN PARTITION partition_expr] WHERE expr;
```

MergeTree engines only. Three-step mechanism:

1. **Mask**: rows get marked in the hidden `_row_exists` system column (`True` = visible, `False` = deleted).
2. **Query rewrite**: `SELECT ... FROM table PREWHERE _row_exists WHERE condition`.
3. **Mutation**: internally `ALTER TABLE table UPDATE _row_exists = 0 WHERE condition`, executed as (a) a count query to find affected parts, then (b) mutation of affected parts — unaffected columns of **wide** parts are hardlinked; **compact** parts (all columns in one file) are fully rewritten.

Physical space is reclaimed only at the next merge; `min_age_to_force_merge_seconds` gives predictable timing (default 0 per the MergeTree settings reference).

Settings:

- `lightweight_deletes_sync` — sync behavior; the fetched docs pages conflict on the default (async return vs "synchronous by default, waiting for all replicas") — verify: `SELECT value, description FROM system.settings WHERE name = 'lightweight_deletes_sync'`.
- `lightweight_mutation_projection_mode` (MergeTree setting) — by default lightweight DELETE **fails on tables with projections**; this setting changes the behavior.
- `lightweight_delete_mode` — whether lightweight DELETE executes as an UPDATE or as an ALTER mutation.

Performance cautions: large deletes slow SELECTs; aggravated by heavy WHERE conditions, full mutation queues, many parts, and compact parts. For complete table wipes prefer `TRUNCATE TABLE`. Permission: `GRANT ALTER DELETE ON db.table TO username;`

## 5. Lightweight UPDATE (patch parts)

```sql
UPDATE [db.]table [ON CLUSTER cluster] SET column1 = expr1 [, ...]
[IN PARTITION partition_expr] WHERE filter_expr;
```

- Writes **patch parts** containing only updated columns/rows; visible to SELECTs immediately, physically merged into base parts later. Insert-like latency; only changed columns are written; SELECTs pay a patch-application overhead (documented average 7-18%).
- Requirements: MergeTree family (incl. Replacing/Collapsing/VersionedCollapsing, Replicated/Shared variants); table settings `enable_block_number_column = 1` and `enable_block_offset_column = 1`.
- Related settings: `update_sequential_consistency`, `update_parallel_mode` (concurrent updates), `apply_patch_parts` (session, default 1).
- Limitations: intended for up to ~10% of the table; frequent small updates risk "too many parts"; primary/partition key columns not updatable; skip indexes don't cover patched columns; not supported with projections.

## 6. On-the-fly mutations

```sql
SET apply_mutations_on_fly = 1;
```

- Required for both issuing the mutation and reading its effect. Updated rows "are marked as updated immediately and subsequent SELECT queries will automatically return with the changed values" — before background materialization.
- Conditions/expressions are stored in ClickHouse Keeper **in memory** and applied during query execution. Supports `ALTER TABLE ... UPDATE` and `... DELETE` on MergeTree-family tables.
- Expression restrictions: only reasonable-size scalar subqueries and constant non-deterministic functions (e.g. `now()`). Governing settings: `mutations_execute_nondeterministic_on_initiator` (default false), `mutations_execute_subqueries_on_initiator` (default false), `mutations_max_literal_size_to_replace` (default 16384 bytes).
- Warning: "should only be used for a small number of operations - perhaps a few dozen at most. Keeper stores conditions in memory, so excessive use impacts cluster stability." Unmaterialized queues degrade SELECTs; throttled via `number_of_mutations_to_delay` / `number_of_mutations_to_throw`.

## 7. Synchronicity settings

- `mutations_sync` — controls whether data-mutating ALTERs wait; **asynchronous by default**. The specific enumerated values (0/1/2) are not confirmed in the fetched docs — verify with `SELECT value, description FROM system.settings WHERE name = 'mutations_sync'`. Docs examples do show `SETTINGS mutations_sync = 1` used to wait for a `MATERIALIZE PROJECTION` mutation.
- `alter_sync` — governs waiting for **metadata-only** ALTERs on replicas (default 1 per the settings index).
- `replication_wait_for_inactive_replica_timeout` — "how long (in seconds) to wait for inactive replicas to execute all ALTER queries"; with `alter_sync = 2`, exceeding it throws `UNFINISHED`.

## 8. system.mutations columns

| Column | Meaning |
|---|---|
| `database`, `table` | target of the mutation |
| `mutation_id` | Keeper znode name (replicated) or data-directory file name (non-replicated) |
| `command` | the mutation command string (text after `ALTER TABLE [db.]table`) |
| `create_time` | when the mutation was submitted |
| `block_numbers.partition_id` | partition IDs (replicated tables; empty otherwise) |
| `block_numbers.number` | block numbers per partition (replicated) or one global sequence |
| `parts_to_do_names` | names of parts still to be mutated |
| `parts_to_do` | count of parts still to be mutated |
| `is_done` | 1 = completed, 0 = in progress |
| `is_killed` | mutation was killed (**only available in ClickHouse Cloud**) |
| `latest_failed_part` | most recent part that could not be mutated |
| `latest_fail_time` | time of the most recent failure |
| `latest_fail_reason` | exception message of the most recent failure |

## 9. KILL QUERY / KILL MUTATION

```sql
KILL QUERY [ON CLUSTER cluster]
  WHERE <where expression to SELECT FROM system.processes query>
  [SYNC|ASYNC|TEST]
  [FORMAT format]

KILL MUTATION
  WHERE <where expression to SELECT FROM system.mutations query>
  [TEST]
  [FORMAT format]
```

- `ON CLUSTER` is required in ClickHouse Cloud / self-managed clusters to kill on all replicas.
- `ASYNC` (default) returns without waiting; `SYNC` waits and reports each stopped process (`kill_status` column: `finished` / `waiting`); `TEST` only checks rights and lists targets.
- Read-only users can kill only their own queries.
- "Changes already made by the mutation are not rolled back." A killed mutation can persist with `is_killed = 1, is_done = 0` if another mutation blocks it.

## 10. OPTIMIZE ... DEDUPLICATE

```sql
OPTIMIZE TABLE [db.]name [ON CLUSTER cluster]
  [PARTITION partition | PARTITION ID 'partition_id']
  [FINAL | FORCE]
  [DEDUPLICATE [BY expression]]

OPTIMIZE TABLE [db.]name DRY RUN PARTS 'part_name1', 'part_name2' [DEDUPLICATE [BY expression]] [CLEANUP]
```

- Initiates an unscheduled merge. MergeTree family (and Buffer) only. "OPTIMIZE can't fix the Too many parts error." Silent no-ops unless `optimize_throw_if_noop` is enabled.
- `FINAL`/`FORCE` merges "even when all the data is already in one part" and even during concurrent merges; `optimize_skip_merged_partitions` can skip already-merged partitions.
- `DEDUPLICATE BY` variants: all columns (bare), `BY *` (excludes MATERIALIZED/ALIAS), explicit list, `BY * EXCEPT col`, `BY COLUMNS('regex')`. The expanded column list must include all ORDER BY and PARTITION BY columns. A row is removed only when all selected column values equal the previous row's.
- DRY RUN simulates a merge without committing (testing/benchmarking); requires explicit active part names in one partition; incompatible with `FINAL` and `PARTITION`.
- On ReplicatedMergeTree, merge tasks run across replicas; waiting follows `alter_sync` (2 = all replicas, 1 = current), bounded by `replication_wait_for_inactive_replica_timeout` (`UNFINISHED` on timeout).
- Cost note: forcing merges of a whole table/partition rewrites it into (ideally) one part — CPU/disk heavy; parts above ~150 GB are not normally merged automatically.
- Insert-time deduplication failures (e.g. `DEFAULT now()` breaking block checksums) are fixed with `insert_deduplication_token` — details in the `clickhouse-expert:data-ingestion` skill.
