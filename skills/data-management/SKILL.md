---
name: data-management
description: Updating and deleting data in ClickHouse - ALTER TABLE UPDATE/DELETE mutations, lightweight DELETE FROM, lightweight UPDATE with patch parts, on-the-fly mutations, KILL MUTATION and system.mutations monitoring, TTL-driven lifecycle (DELETE, GROUP BY rollup, RECOMPRESS, TO DISK/VOLUME), OPTIMIZE TABLE DEDUPLICATE, TRUNCATE, and partition operations (DROP/DETACH/ATTACH/MOVE/REPLACE/FREEZE PARTITION). Use when modifying or removing existing rows, choosing between mutation vs lightweight delete vs partition drop vs TTL, deduplicating after the fact, killing a stuck mutation, or managing retention and partitions.
---

# ClickHouse Data Management (updates, deletes, TTL, partitions)

ClickHouse stores data in immutable parts, so row modification is fundamentally different from OLTP databases: classic `ALTER TABLE ... UPDATE/DELETE` are **mutations** that rewrite whole parts asynchronously, while newer lightweight mechanisms mask or patch rows and defer physical work to merges. This skill covers every documented update/delete mechanism, how to pick between them, TTL-driven lifecycle, after-the-fact deduplication, and the full partition-operation toolbox.

## Decision guide — which mechanism when

Updating data (four documented options):

| Mechanism | Use when | Cost profile |
|---|---|---|
| `ALTER TABLE ... UPDATE` (mutation) | "larger scale data management, particularly when an update aligns with your table partitioning" | rewrites entire columns/parts; I/O-intensive; baseline query speed after completion |
| Lightweight `UPDATE ... SET` (patch parts) | "most scenarios, particularly when running frequent, small UPDATEs (up to ~10% of table)" | immediate visibility; 7-18% average query slowdown; no full-column rewrite |
| `ReplacingMergeTree` (re-insert with new version) | "updating large amounts of data" | "up to 4,700x faster than mutations for single-row updates", but FINAL reads cost 21-550% overhead |
| `CollapsingMergeTree` (sign rows) | frequent individual-row updates; maintaining latest object state; **allows modifying sorting-key values** (Replacing does not) | append-only writes; defensive read queries |

Deleting data (four documented methods, plus TTL):

| Method | Syntax | Best for |
|---|---|---|
| Lightweight delete | `DELETE FROM table WHERE ...` | small data volumes; preferred default |
| Delete mutation | `ALTER TABLE table DELETE WHERE ...` | "compliance requiring immediate disk removal" |
| Truncate | `TRUNCATE TABLE db.table` | removing all table data (lightweight) |
| Drop partition | `ALTER TABLE table DROP PARTITION expr` | removing all partition data (cheap bulk delete) |
| TTL | `TTL expr DELETE [WHERE ...]` | automatic, recurring retention |

Documented rule of thumb: "lightweight deletes should be preferred over mutations if the existence of the deleted data on disk can be tolerated." For engine-level modeling of updates/deletes (ReplacingMergeTree, CollapsingMergeTree, TTL clauses at CREATE time), use the `clickhouse-expert:schema-design` skill.

## Updating data

### ALTER TABLE ... UPDATE (mutation)

```sql
ALTER TABLE [db.]table [ON CLUSTER cluster]
UPDATE column1 = expr1 [, ...] [IN PARTITION partition_id] WHERE filter_expr;
```

- The `ALTER TABLE` prefix is deliberate: "a heavy operation not designed for frequent use." Mutations "rewrite whole data parts" — even a one-row change rewrites every part containing a match.
- `filter_expr` must return `UInt8`; non-zero triggers the update. Values are cast to column types via `CAST`. Multiple assignments separated by commas.
- **Cannot update columns used in the primary/sorting key or partition key.**
- **Asynchronous by default.** Synchronicity is controlled by `mutations_sync` — the enumerated values are not confirmed in the fetched docs; verify on your server:

```sql
SELECT value, description FROM system.settings WHERE name = 'mutations_sync';
```

- Not atomic: concurrent SELECTs may see a mix of mutated and unmutated parts. "Mutations do not block inserts in any way." Mutations are totally ordered by creation order relative to each other.
- **Irreversible**: "mutations can't be rolled back once submitted and will continue to execute even after server restarts unless explicitly cancelled."

### Lightweight UPDATE (patch parts)

```sql
UPDATE [db.]table [ON CLUSTER cluster] SET column1 = expr1 [, ...]
[IN PARTITION partition_expr] WHERE filter_expr;
```

- Implemented with **patch parts** — "a special kind of data part that contains only the updated columns and rows." Changes are immediately visible to SELECTs; physical materialization happens during later merges. INSERT-like latency.
- Requirements: MergeTree-family engine (incl. Replacing/Collapsing/VersionedCollapsing and Replicated/Shared variants) and two table settings enabled: `enable_block_number_column` and `enable_block_offset_column`.
- Limitations: designed for "up to about 10% of the table"; frequent small updates risk "too many parts"; primary/partition key columns cannot be updated; skip indexes don't apply to patched columns; not supported on tables with projections.

### On-the-fly mutations

```sql
SET apply_mutations_on_fly = 1;
```

With this enabled (for both the mutation and subsequent queries), `ALTER TABLE ... UPDATE/DELETE` results are visible immediately: conditions are kept in Keeper memory and applied at SELECT time while background materialization catches up. Warning: "should only be used for a small number of operations - perhaps a few dozen at most"; a growing unmaterialized queue degrades SELECTs (`number_of_mutations_to_delay` / `number_of_mutations_to_throw` mitigate).

## Deleting data

### Lightweight DELETE

```sql
DELETE FROM [db.]table [ON CLUSTER cluster] [IN PARTITION partition_expr] WHERE expr;
-- e.g.
DELETE FROM hits WHERE Title LIKE '%hello%';
```

MergeTree engines only. Mechanics:

1. Rows are masked via the hidden **`_row_exists`** column (`True` visible / `False` deleted).
2. SELECTs are internally rewritten to `SELECT ... FROM table PREWHERE _row_exists WHERE condition`.
3. Under the hood the DELETE runs as `ALTER TABLE table UPDATE _row_exists = 0 WHERE condition`; unaffected wide parts are hardlinked, affected compact parts are fully rewritten.

Physical removal happens only at **the next merge**; for predictable timing use `min_age_to_force_merge_seconds` or an `ALTER TABLE ... DELETE` mutation instead. Limitations: by default DELETE **fails on tables with projections** (`lightweight_mutation_projection_mode` changes this); large deletes, heavy WHERE clauses, full mutation queues, and compact parts all degrade performance. Requires `GRANT ALTER DELETE ON db.table TO user;`. Sync behavior is governed by `lightweight_deletes_sync` — the docs pages disagree on the default behavior (one describes async return, a guide says "synchronous by default, waiting for all replicas"); verify with `SELECT value, description FROM system.settings WHERE name = 'lightweight_deletes_sync'`.

### ALTER TABLE ... DELETE (mutation)

```sql
ALTER TABLE [db.]table [ON CLUSTER cluster] DELETE [IN PARTITION partition_expr] WHERE filter_expr;
```

Rewrites all parts containing matching rows — "extremely IO-heavy" but guarantees the data leaves disk (compliance/GDPR-style requirements). `DELETE FROM` is documented as "considerably faster" where mask-then-merge is acceptable.

### TRUNCATE and DROP

```sql
TRUNCATE TABLE [IF EXISTS] [db.]name [ON CLUSTER cluster] [SYNC];
TRUNCATE [ALL] TABLES FROM [IF EXISTS] db [LIKE | ILIKE | NOT LIKE '<pattern>'] [ON CLUSTER cluster];
TRUNCATE DATABASE [IF EXISTS] db [ON CLUSTER cluster];   -- not supported for Replicated databases
DROP TABLE [IF EXISTS] [IF EMPTY] [db.]name [ON CLUSTER cluster] [SYNC];
```

TRUNCATE is "a lightweight operation". Unsupported engines: View, File, URL, Buffer, Null. Note: "By default, tables larger than 50 GB cannot be dropped without explicit configuration."

### DROP / DETACH PARTITION — the cheap bulk delete

```sql
ALTER TABLE table_name [ON CLUSTER cluster] DROP PARTITION|PART partition_expr;    -- deletes data, ~10 min
ALTER TABLE table_name [ON CLUSTER cluster] DETACH PARTITION|PART partition_expr;  -- moves to detached/ (reattachable)
```

Dropping a partition is a metadata/file operation — "far cheaper than row-level deletion". This is the reason to align `PARTITION BY` with your retention scheme at design time (see `clickhouse-expert:schema-design`). The full partition-operation set (ATTACH/REPLACE/MOVE/FETCH/FREEZE...) is in `references/partition-operations.md`.

## Monitoring and killing mutations

```sql
-- All pending mutations
SELECT database, table, mutation_id, command, create_time,
       parts_to_do, is_done, latest_fail_reason
FROM system.mutations
WHERE is_done = 0;

-- Cancel one (ON CLUSTER required on Cloud / clusters to kill on all replicas)
KILL MUTATION
WHERE database = 'default' AND table = 'events' AND mutation_id = 'mutation_42.txt'
[TEST] [FORMAT format];
```

- `TEST` only checks rights and lists what would be stopped. **"Changes already made by the mutation are not rolled back."** A killed mutation may remain with `is_killed = 1, is_done = 0` while another mutation blocks it (`is_killed` is only available in ClickHouse Cloud).
- `latest_failed_part` / `latest_fail_time` / `latest_fail_reason` explain stuck mutations.

## TTL-driven lifecycle

```sql
-- Retention with per-class rules
CREATE TABLE events (event String, time DateTime, value UInt64)
ENGINE = MergeTree
ORDER BY (event, time)
TTL time + INTERVAL 1 MONTH DELETE WHERE event != 'error',
    time + INTERVAL 6 MONTH DELETE WHERE event = 'error';

-- Rollup instead of delete
TTL d + INTERVAL 1 MONTH GROUP BY k1, k2 SET x = max(x), y = min(y)

-- Cheaper storage instead of delete
TTL d + INTERVAL 1 MONTH RECOMPRESS CODEC(ZSTD(17)),
    d + INTERVAL 1 WEEK TO VOLUME 'warm', d + INTERVAL 2 WEEK TO DISK 'cold'
```

Operational facts:

- TTL applies during merges — "by default, your TTL rules will be applied to your table at least once every 4 hours" (`merge_with_ttl_timeout` = 14400 s; `merge_with_recompression_ttl_timeout` = 14400 s). ClickHouse also runs off-schedule merges when it detects expired data; to guarantee clean reads run `OPTIMIZE TABLE tab FINAL` first.
- `ttl_only_drop_parts` (default 0): drop entire parts whose rows are all expired instead of rewriting them. Best practice: "align partition keys with TTL expressions to enable efficient partition-level deletion."
- Change/remove/apply TTL on existing tables:

```sql
ALTER TABLE tab MODIFY TTL d + INTERVAL 30 DAY;
ALTER TABLE tab REMOVE TTL;
ALTER TABLE tab MATERIALIZE TTL;   -- re-evaluate TTL for existing data
```

- Never use non-deterministic functions (`now()`, `rand()`) in TTL expressions — they are "re-evaluated on every merge, leading to unpredictable deletion behavior."
- TTL moves to disk/volume are not supported in ClickHouse Cloud. Full TTL grammar lives in the `clickhouse-expert:schema-design` skill (`references/ttl-codecs.md` there).

## Deduplication after the fact

```sql
OPTIMIZE TABLE [db.]name [ON CLUSTER cluster]
  [PARTITION partition | PARTITION ID 'partition_id']
  [FINAL | FORCE]
  [DEDUPLICATE [BY expression]];
```

`DEDUPLICATE` removes fully identical rows (MergeTree family only). Column-set variants:

- `DEDUPLICATE` — all columns must match
- `DEDUPLICATE BY *` — all except MATERIALIZED/ALIAS columns
- `DEDUPLICATE BY col1, col2` — explicit list
- `DEDUPLICATE BY * EXCEPT col1` — exclusion
- `DEDUPLICATE BY COLUMNS('regex')` — regex selection

Constraint: the column list "must include all columns specified in row ordering expression and partitioning expression." `FINAL`/`FORCE` forces the merge even for a single part; `optimize_throw_if_noop` makes no-op merges raise. On Replicated tables, replica waiting follows `alter_sync` bounded by `replication_wait_for_inactive_replica_timeout` (exceeding it throws `UNFINISHED`).

Remember: deduplication in ClickHouse is **eventual** — "at any moment in time your table can still have duplicates." For continuous dedup, model it with ReplacingMergeTree (see `clickhouse-expert:schema-design`). For insert-time deduplication (`insert_deduplication_token`, replicated dedup windows), use the `clickhouse-expert:data-ingestion` skill.

## Common pitfalls

- **Treating mutations like OLTP updates.** Each mutation rewrites affected parts; even small changes cause "a substantial spike in disk I/O". Apply them "with caution and sparingly."
- **Expecting rollback.** Neither KILL MUTATION nor server restart undoes already-mutated parts.
- **`OPTIMIZE` as a fix for part explosion** — "OPTIMIZE can't fix the 'Too many parts' error."
- **Assuming lightweight DELETE frees disk.** Rows stay on disk until the next merge; for immediate removal use `ALTER TABLE ... DELETE` or `DROP PARTITION`.
- **Lightweight DELETE/UPDATE on tables with projections** — fails or is unsupported by default (`lightweight_mutation_projection_mode` for deletes).
- **Updating key columns** — impossible via any mutation or lightweight update; requires re-insert modeling (CollapsingMergeTree allows changing sorting-key values by cancel+state rows).
- **Non-deterministic TTL expressions** and TTL expectations of immediacy (4-hour default cadence).
- **Forgetting `IN PARTITION`** — scoping `UPDATE`/`DELETE` to a partition avoids touching parts that cannot match.

## When to read the references

- Read `references/mutations-reference.md` for full mutation mechanics, lightweight UPDATE/DELETE internals and settings, on-the-fly mutation settings, the complete `system.mutations` column list, and KILL QUERY/KILL MUTATION syntax.
- Read `references/partition-operations.md` for the complete `ALTER TABLE ... PARTITION` operation set (DETACH/DROP/ATTACH/REPLACE/MOVE/FETCH/FREEZE/UNFREEZE/CLEAR/FORGET/REWRITE PARTS), partition-expression syntax, and TRUNCATE/DROP statement forms.

## Sources

- https://clickhouse.com/docs/concepts/features/operations/update/overview
- https://clickhouse.com/docs/sql-reference/statements/alter/update
- https://clickhouse.com/docs/sql-reference/statements/update
- https://clickhouse.com/docs/sql-reference/statements/alter/delete
- https://clickhouse.com/docs/sql-reference/statements/delete
- https://clickhouse.com/docs/concepts/features/operations/delete/lightweight-delete
- https://clickhouse.com/docs/concepts/features/operations/delete/ttl
- https://clickhouse.com/docs/deletes
- https://clickhouse.com/docs/guides/developer/mutations
- https://clickhouse.com/docs/guides/developer/on-the-fly-mutations
- https://clickhouse.com/docs/concepts/best-practices/avoid-mutations
- https://clickhouse.com/docs/operations/system-tables/mutations
- https://clickhouse.com/docs/sql-reference/statements/kill
- https://clickhouse.com/docs/sql-reference/statements/optimize
- https://clickhouse.com/docs/guides/developer/deduplication
- https://clickhouse.com/docs/sql-reference/statements/truncate
- https://clickhouse.com/docs/sql-reference/statements/drop
- https://clickhouse.com/docs/sql-reference/statements/alter/partition
- https://clickhouse.com/docs/sql-reference/statements/alter/ttl
- https://clickhouse.com/docs/engines/table-engines/mergetree-family/mergetree
