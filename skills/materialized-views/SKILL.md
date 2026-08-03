---
name: materialized-views
description: ClickHouse materialized views - incremental (insert-trigger) MVs with TO target tables, SummingMergeTree/AggregatingMergeTree aggregation patterns with -State/-Merge, Null-engine ingest transforms, cascading/chained MVs, MV JOIN pitfalls, UNION ALL workarounds, parallel_view_processing, ALTER TABLE MODIFY QUERY, and refreshable materialized views (REFRESH EVERY/AFTER, APPEND, DEPENDS ON, SYSTEM REFRESH VIEW, system.view_refreshes). Use when creating or debugging a materialized view, pre-aggregating data at insert time, choosing incremental vs refreshable, scheduling periodic query refreshes, or fixing MVs that miss data or slow down inserts.
---

# ClickHouse Materialized Views

Incremental MVs are **insert triggers**: they run their SELECT on each freshly inserted block and write the result to a target table, shifting computation from query time to insert time. Refreshable MVs periodically re-run their full query and store the result. This skill covers both, their target-engine patterns, and every documented pitfall. For target-table engine internals (SummingMergeTree merge rules etc.), use the `clickhouse-expert:schema-design` skill; for Kafka/S3Queue source pipelines, use `clickhouse-expert:data-ingestion`.

## Decision guide: incremental vs refreshable

| Need | Choose |
|---|---|
| Real-time results with every insert; single-table aggregation/filtering; petabyte scale | **Incremental** — "ClickHouse automatically applies the materialized view's query to the new data block"; scales best |
| Complex multi-table JOINs / denormalization; Top-N; acceptable staleness; dbt-like DAG dependencies | **Refreshable** — full query re-executed on a schedule |
| Cached lookup/current-state table | Refreshable (default REPLACE mode: atomic overwrite each refresh) |
| Periodic snapshots / history accumulation | Refreshable with `APPEND` |
| Key-value lookups instead of an MV JOIN | Dictionary — use the `clickhouse-expert:dictionaries-udfs` skill |

Refreshable warnings (documented): tune frequency to load; query runtime must be well under the refresh interval; result set must not grow unbounded.

## Incremental MV: core semantics

```sql
CREATE MATERIALIZED VIEW [IF NOT EXISTS] [db.]name [ON CLUSTER cluster]
[TO [db.]target [(columns)]] [ENGINE = engine] [POPULATE]
[DEFINER = { user | CURRENT_USER }] [SQL SECURITY { DEFINER | NONE }]
AS SELECT ...
```

- **Trigger, not poll**: runs only on INSERT into the source table. UPDATE/DELETE/`DROP PARTITION` on existing source data do NOT touch the MV.
- **Sees only the inserted block**: `GROUP BY`/`DISTINCT`/`ORDER BY`/`LIMIT` in the MV apply per insertion block only. Cross-batch aggregation must come from the target engine (SummingMergeTree / AggregatingMergeTree merges).
- **Column mapping is by NAME, not position**. Missing columns get default values (even for non-Nullable types). "A safe practice would be to add aliases for every column."
- **TO vs inner table**: with `TO [db.]name` the MV writes into your explicit target (recommended; supports the DETACH/ALTER/ATTACH workflow; `POPULATE` cannot be combined with `TO`). Without `TO`, an `ENGINE` is required and data lives in an implicit inner table owned by the view; `CREATE OR REPLACE` without `TO` drops that inner table (data loss).
- Align MV `GROUP BY` columns with the target table's `ORDER BY` when using SummingMergeTree/AggregatingMergeTree — misalignment causes inefficient merging / data discrepancies.
- MVs appear in `SHOW TABLES`; drop with `DROP VIEW` (or `DROP TABLE`).

### POPULATE caveat

`POPULATE` backfills existing data at creation, BUT "data inserted in the table during the view creation will not be inserted in it" — concurrent inserts are missed. Not supported in Replicated databases or ClickHouse Cloud, and incompatible with `TO`. Documented alternative: create the MV without POPULATE, then backfill with `INSERT INTO target SELECT ...`.

## Pattern 1: SummingMergeTree rollup (worked example)

```sql
CREATE TABLE up_down_votes_per_day
(
  `Day` Date, `UpVotes` UInt32, `DownVotes` UInt32
)
ENGINE = SummingMergeTree
ORDER BY Day;

CREATE MATERIALIZED VIEW up_down_votes_per_day_mv TO up_down_votes_per_day AS
SELECT toStartOfDay(CreationDate)::Date AS Day,
       countIf(VoteTypeId = 2) AS UpVotes,
       countIf(VoteTypeId = 3) AS DownVotes
FROM votes
GROUP BY Day;
```

Reading — merges are asynchronous, so rows per key may temporarily be unmerged. Either `FINAL`:

```sql
SELECT Day, UpVotes, DownVotes FROM up_down_votes_per_day FINAL ORDER BY Day ASC LIMIT 10;
```

or re-aggregate on the ordering key (documented as more flexible):

```sql
SELECT Day, sum(UpVotes) AS UpVotes, sum(DownVotes) AS DownVotes
FROM up_down_votes_per_day GROUP BY Day ORDER BY Day ASC LIMIT 10;
```

Documented outcome: 238M vote rows -> 5,723 daily rows; query 0.133 s -> 0.004 s (~25x).

## Pattern 2: AggregatingMergeTree with -State/-Merge (worked example)

For aggregations where partial results cannot simply be summed (avg, quantiles): store aggregate **states** ("simply averaging the averages of sub-ranges produces incorrect results").

```sql
CREATE TABLE posts_null AS posts ENGINE = Null;   -- ingest trigger table; raw rows discarded

CREATE TABLE post_stats_per_day
(
  `Day` Date,
  `Score_quantiles` AggregateFunction(quantile(0.999), Int32),
  `AvgCommentCount` AggregateFunction(avg, UInt8)
)
ENGINE = AggregatingMergeTree
ORDER BY Day;

CREATE MATERIALIZED VIEW post_stats_mv TO post_stats_per_day AS
SELECT toStartOfDay(CreationDate) AS Day,
       quantileState(0.999)(Score) AS Score_quantiles,
       avgState(CommentCount) AS AvgCommentCount
FROM posts_null
GROUP BY Day;

INSERT INTO posts_null SELECT * FROM posts;   -- backfill through the Null table

SELECT Day,
       quantileMerge(0.999)(Score_quantiles),
       avgMerge(AvgCommentCount)
FROM post_stats_per_day
GROUP BY Day ORDER BY Day DESC LIMIT 10;
```

Rule: `-State` suffix in the MV, matching `-Merge` suffix at read time. The **Null engine input pattern** (insert into a Null table, attach MVs) is the canonical "transformation-only ingest": views get the data, raw rows are never stored.

## Pattern 3: chaining / cascading MVs

MVs can read from another MV's target table (source -> MV1 -> monthly table -> MV2 -> yearly table). Key documented limitation: a cascaded view receives "the inserted block, not the final result in your table" — with CollapsingMergeTree/ReplacingMergeTree intermediates, downstream MVs see pre-collapse/pre-replace blocks. When chaining `AggregateFunction` columns, the downstream MV reads with `-Merge` and the upstream writes with `-State` (e.g. `sumState` -> `sumMerge`). Multiple MVs may also write into ONE shared target (many-to-one); pad the non-populated measures with `0` in each view so columns align by name.

## MVs and JOINs (major pitfall area)

"The materialized view only triggers on inserts to the source table (the **left-most** table in the query)." Right-side changes never fire the view — you get snapshot-like semantics against reference data.

Documented 8-point best-practice list:
1. Only the left-most table triggers the MV; right-side changes don't trigger updates.
2. Joined data must exist BEFORE inserting into the source — the JOIN is evaluated at insert time; missing rows produce unmatched rows or nulls.
3. Select only the required columns from joined tables (memory + insert latency).
4. JOINs raise insert cost, especially with large right-side tables — benchmark with production-like data.
5. Prefer Dictionaries for key-value lookups.
6. With SummingMergeTree/AggregatingMergeTree targets, match `GROUP BY` to the target `ORDER BY`.
7. Alias overlapping column names.
8. For high-throughput ingest consider staging tables, pre-joins, Dictionaries, or Refreshable MVs.

**Source-substitution rule**: inside the MV query, references to the source table are replaced by ONLY the inserted block. A subquery/JOIN on the source table therefore sees just the new rows, while joining through a normal VIEW of the same table pulls the whole table — two MVs written those two ways return different results.

**Filter-the-right-side optimization** (documented: single-row insert latency ~7.5 s -> ~0.58 s against a 90M-row dimension table):

```sql
CREATE MATERIALIZED VIEW daily_badges_by_user_mv TO daily_badges_by_user
AS SELECT toDate(Date) AS Day, b.UserId, u.DisplayName,
    countIf(Class = 'Gold') AS Gold,
    countIf(Class = 'Silver') AS Silver,
    countIf(Class = 'Bronze') AS Bronze
FROM badges AS b
LEFT JOIN
(
    SELECT Id, DisplayName
    FROM users
    WHERE Id IN (SELECT UserId FROM badges)   -- 'badges' here = only the inserted block
) AS u ON b.UserId = u.Id
GROUP BY Day, b.UserId, u.DisplayName;
```

## UNION ALL workaround

`UNION ALL` is not directly supported inside an MV definition. Workaround: **one MV per SELECT branch**, all with `TO` the same target table; each triggers independently on its own source. See `references/incremental-mv-patterns.md` for the full user_activity worked example with `argMaxState`/`argMaxMerge`.

## CTEs inside MVs

Non-recursive CTEs are allowed but are **inlined, not materialized** — a CTE referencing an external table re-executes on every insert. Use CTEs only against the primary source table or small reference tables.

## Error handling and parallelism

- Errors are non-deterministic: blocks written before an exception persist; by default a failed dependent-view insert fails the entire INSERT.
- Exactly-once to source + all views: retry the failed INSERT with `insert_deduplicate` + `deduplicate_blocks_in_dependent_materialized_views`.
- `materialized_views_ignore_errors = true` only changes reporting: view errors become logged warnings and the INSERT succeeds (delivery becomes partial). Defaults to `true` for `system.*_log` tables.
- `parallel_view_processing` — default `0`: MVs attached to a table execute sequentially in **uuid order**. Set `1` for parallel execution (documented ~3.8 s -> ~1.6 s with three sleeping MVs) at the cost of ordering guarantees and higher CPU/memory. Keep `0` when views chain or you need deterministic debugging.
- Note: the canonical settings-reference entries for these MV settings were not verifiable in the docs snapshot; confirm on your server with `SELECT value, description FROM system.settings WHERE name = 'parallel_view_processing'`.

## Changing an MV: ALTER TABLE ... MODIFY QUERY

Changes the SELECT "without interrupting ingestion process"; does not change target-table structure or the MV's column definitions; only new inserts reflect the new query. Most useful with `TO` targets (evolve source/target schemas independently, then swap the query). Without `TO`, only the SELECT section can change and new columns cannot be added. Columns "do not have to match in a materialized view and TO (destination table)".

## Refreshable MVs (essentials)

```sql
CREATE MATERIALIZED VIEW [IF NOT EXISTS] [db.]name [ON CLUSTER cluster]
REFRESH [EVERY|AFTER interval [OFFSET interval]]
[RANDOMIZE FOR interval]
[DEPENDS ON [db.]name [, ...]]
[SETTINGS refresh_retries = N, ...]
[APPEND]
[TO [db.]target] [(columns)] [ENGINE = engine]
[EMPTY]
AS SELECT ...
-- interval: number SECOND|MINUTE|HOUR|DAY|WEEK|MONTH|YEAR
```

- `EVERY` aligns to wall-clock (e.g. `EVERY 1 DAY` = midnight UTC; `OFFSET` shifts it); `AFTER` = delay after the previous refresh completes (no `OFFSET`); `RANDOMIZE FOR` jitters the time.
- No insert trigger: source inserts do NOT flow through automatically; data changes only at refresh.
- No SELECT restrictions: table functions, views, `UNION`, `JOIN` all allowed (unlike incremental MVs' behavioral pitfalls).
- Default mode atomically **replaces** the target contents each refresh; `APPEND` inserts instead (non-atomic, like `INSERT INTO ... SELECT`); APPEND cannot be added/removed later via ALTER.
- `EMPTY` skips the initial refresh. At most one refresh per view at a time; no backlog of missed refreshes.
- `DEPENDS ON` only works between refreshable MVs; name the **view**, not its TO table; a wrong dependency leaves the view permanently in state `MissingDependencies`.
- Replicated databases: replicas coordinate so only one refreshes (use ReplicatedMergeTree targets); `SETTINGS all_replicas = 1` disables coordination in APPEND mode.

Manage and monitor:

```sql
SYSTEM REFRESH VIEW db.mv;      -- immediate out-of-schedule refresh
SYSTEM WAIT VIEW db.mv;         -- wait for completion / surface the error
SYSTEM STOP VIEW db.mv;  SYSTEM START VIEW db.mv;  SYSTEM CANCEL VIEW db.mv;
ALTER TABLE db.mv MODIFY REFRESH EVERY 30 MINUTE;  -- replaces ALL refresh parameters at once

SELECT database, view, status, last_success_time, last_refresh_time,
       next_refresh_time, progress, exception
FROM system.view_refreshes;
```

## Deprecated

Window View (`CREATE WINDOW VIEW`, tumble/hop windows) and Live View are deprecated; Window View is experimental (`allow_experimental_window_view`), unsupported in ClickHouse Cloud, and not recommended for new work.

## Common pitfalls

- Expecting the MV to see the whole source table: it sees only the inserted block (affects GROUP BY totals, subqueries, joins).
- `POPULATE` racing concurrent inserts (rows missed) and its Cloud/Replicated unavailability.
- Inserting into a right-side JOIN table and expecting the MV to fire — it never will.
- `GROUP BY` not matching the target's `ORDER BY` on Summing/AggregatingMergeTree targets.
- Reading `AggregateFunction` columns without `-Merge` functions (binary states, not values).
- Forgetting `FINAL` or re-aggregation on Summing/Aggregating targets while merges are pending.
- `CREATE OR REPLACE MATERIALIZED VIEW` without `TO` drops the inner table and its data; requires Atomic or Replicated database engines. `OR REPLACE` and `IF NOT EXISTS` are mutually exclusive.
- Refreshable: refresh interval shorter than query runtime silently stretches the effective period (a 1-minute schedule with a 2-minute query refreshes every 2 minutes).

## When to read the references

Read `references/incremental-mv-patterns.md` for full worked examples: lookup-table MV for an alternate ordering key, the complete JOIN demo (badges/users), the mvw1-vs-mvw2 source-substitution demo, the UNION ALL two-MV rewrite, cascading monthly->yearly pipeline, many-to-one target, CTE example, and the parallel_view_processing experiment.
Read `references/refreshable-mv.md` for full refreshable syntax semantics, refresh settings table, DEPENDS ON rules, replicated coordination, all SYSTEM view commands, the complete system.view_refreshes column reference, and worked denormalization/snapshot examples.

## Sources

- https://clickhouse.com/docs/sql-reference/statements/create/view
- https://clickhouse.com/docs/materialized-view/incremental-materialized-view
- https://clickhouse.com/docs/materialized-view/refreshable-materialized-view
- https://clickhouse.com/docs/guides/developer/cascading-materialized-views
- https://clickhouse.com/docs/best-practices/use-materialized-views
- https://clickhouse.com/docs/sql-reference/statements/alter/view
- https://clickhouse.com/docs/operations/system-tables/view_refreshes
- https://clickhouse.com/docs/engines/table-engines/mergetree-family/aggregatingmergetree
- https://clickhouse.com/docs/engines/table-engines/mergetree-family/summingmergetree
- https://clickhouse.com/docs/reference/engines/table-engines/special/null
