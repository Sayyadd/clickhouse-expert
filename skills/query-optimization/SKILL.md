---
name: query-optimization
description: Diagnoses and fixes slow ClickHouse queries. Covers reading EXPLAIN output (indexes=1, Granules x/y, PLAN, PIPELINE, ESTIMATE), sparse primary index mechanics and ORDER BY column ordering, data skipping indexes, projections, PREWHERE, JOIN algorithm tuning (join_algorithm, GLOBAL JOIN, dictionary joins), query cache, and profiling with system.query_log, system.processes, trace_log flamegraphs, and clickhouse-benchmark. Use when a ClickHouse query is slow, scans too many rows or granules, runs out of memory in a JOIN or GROUP BY, or when working with EXPLAIN, skip index, projection, PREWHERE, join_algorithm, or query cache.
---

# ClickHouse Query Optimization

Systematic diagnosis and repair of slow ClickHouse queries: verify how much data a query actually reads (granules, parts, bytes), understand why the primary index did or did not prune, then apply the right fix — key reordering, skip index, projection, PREWHERE, a better join algorithm, or caching. All techniques below are verifiable with EXPLAIN and system tables.

## Slow-query diagnosis workflow

1. Find the slow queries:
```sql
SELECT type, event_time, query_duration_ms, query, read_rows, tables
FROM clusterAllReplicas(default, system.query_log)
WHERE has(databases, 'database_name') AND type='QueryFinish'
ORDER BY query_duration_ms DESC LIMIT 5
```
Triage fields: `query_duration_ms`, `read_rows`, `memory_usage`, `ProfileEvents`.
2. `EXPLAIN indexes = 1 <query>` — read `Parts: a/b` and `Granules: a/b` per index stage (`Partition Min-Max` → `Partition` → `PrimaryKey` → `Skip`). `Granules: 1076/1083` on `PrimaryKey` means the index eliminated almost nothing. Check `Search Algorithm`: `generic exclusion search` means the filter is not on the leading key column.
3. `EXPLAIN PLAN actions = 1` — which predicates moved to PREWHERE; `ReadFromMergeTree` shows `ReadType`/`Parts`/`Granules`.
4. `EXPLAIN projections = 1` / `EXPLAIN ESTIMATE` / `EXPLAIN PIPELINE` — projection choice, estimated parts/rows/marks, parallelism.
5. `SET send_logs_level = 'trace'` — shows skip-index granule drops (`Index 'vix' has dropped 6102/6104 granules.`); `'test'` level shows PREWHERE step-by-step condition movement.
6. Force-fail instead of silently full-scanning: `force_primary_key = 1`, `force_index_by_date = 1`, `force_data_skipping_indices = '<name>'`.
7. Benchmark each change in isolation with `clickhouse-benchmark`, with `SET enable_filesystem_cache = 0` for clean measurements. Implement optimizations one at a time and track metrics for each change.

## Sparse primary index mechanics

- Data is organized into **granules** (default 8,192 rows, `index_granularity` table setting). The primary index stores the key values of the **first row of each granule** — one entry per granule, compact enough to sit in memory. Each data part has its own primary index.
- Query execution: load index → identify candidate granules → read only those granules (located via `*.mrk` mark files storing `block_offset` + `granule_offset` per granule).
- Filter on the **first** key column → **binary search** (e.g. 1 of 1,083 granules selected, ~19 steps on an 8.87M-row table).
- Filter on a **later** key column → **generic exclusion search**, effective only when the predecessor key column has low(er) cardinality. With a high-cardinality predecessor it selects almost everything (1076/1083 granules in the docs example — nearly a full scan).

**Ordering rule:** order compound key columns by **ascending cardinality**. Docs measurement: `WHERE UserID = 112304` on key `(URL, UserID, IsRobot)` (descending cardinality) processed 7.92M rows in 0.026 s; on `(IsRobot, UserID, URL)` (ascending) 20.32K rows in 0.003 s. Reordering also shrank the compressed `UserID` column from 11.24 MiB to 877.47 KiB. Best-practice guidance: 4-5 key columns is typically sufficient; the ordering key cannot be modified after table creation. For key design details, use the `clickhouse-expert:schema-design` skill.

**Need fast filtering on a second, unrelated column?** Three documented options:

| Option | Sync | Routing | Notes |
|---|---|---|---|
| Secondary table with different `ORDER BY` | manual | you route queries explicitly | data duplicated |
| Materialized view (`POPULATE`, own `PRIMARY KEY`) | automatic on insert | you query the MV table | data duplicated |
| Projection (`ADD PROJECTION ... ORDER BY`) | automatic | **optimizer routes automatically** | most transparent |

Inspect index contents with `mergeTreeIndex('db', 'table')` table function.

## EXPLAIN toolkit (summary)

| Form | Shows | Key settings |
|---|---|---|
| `EXPLAIN AST` | abstract syntax tree | `graph` |
| `EXPLAIN SYNTAX` | AST after syntax optimization | `oneline`, `run_query_tree_passes` |
| `EXPLAIN QUERY TREE` | resolved query tree (analyzer) | `passes` (`-1` = all), `dump_passes` |
| `EXPLAIN PLAN` (= `EXPLAIN`) | execution plan steps | `indexes=1`, `actions=1`, `projections=1`, `header=1`, `json=1` |
| `EXPLAIN PIPELINE` | processor graph, parallelism | `graph=1`, `compact=0` |
| `EXPLAIN ANALYZE` | **executes** query, runtime metrics per step | `processors=1` |
| `EXPLAIN ESTIMATE` | estimated `parts`, `rows`, `marks` per table | — |
| `EXPLAIN WHATIF` | estimated skip-index benefit | — |

Reading `indexes = 1`: index types appear in application order; `Parts: a/b` / `Granules: a/b` = a selected out of b candidates entering that stage; `Skip` entries carry `Name` and `Description` (type + GRANULARITY) so you can confirm which skip index fired. Full forms, settings defaults, and example outputs: see references.

## PREWHERE

PREWHERE filters before loading non-filter columns: only granules surviving each successive condition have the next column's aligned granules read. `optimize_move_to_prewhere` is enabled by default (automatic movement with size-ordering since v23.2): filter columns are evaluated smallest-uncompressed-size first; from v23.11 column statistics can order by actual selectivity instead. Docs measurement (same query, same 2.31M rows processed): 23.36 MB read / 0.056 s without PREWHERE vs 6.74 MB / 0.017 s with it.

Gotcha: **PREWHERE reduces data read, not rows processed** — `read_rows` stays identical, bytes drop. Manual `PREWHERE` is mostly useful on wide tables with selective filters. Verify with `EXPLAIN PLAN actions = 1` or `SETTINGS send_logs_level = 'test'`.

## Data skipping indexes

MergeTree-family only. Declared as `INDEX name expr TYPE type(...) [GRANULARITY g]` where GRANULARITY multiplies `index_granularity` (GRANULARITY 4 × 8192 = 32,768-row blocks).

```sql
ALTER TABLE skip_table ADD INDEX vix my_value TYPE set(100) GRANULARITY 2;
ALTER TABLE skip_table MATERIALIZE INDEX vix;   -- required for existing data; a mutation
SET send_logs_level='trace';
SELECT * FROM skip_table WHERE my_value IN (125, 700);
-- trace: Index 'vix' has dropped 6102/6104 granules.
```

Type selection: `minmax` for ranges/loosely-sorted columns (cheapest to apply); `set(max_rows)` for values clumped within granules but dispersed overall (doesn't work with ranges); `bloom_filter([fpr])` (default fpr 0.025) for membership tests over many discrete values; `text` inverted index for full-text search — `tokenbf_v1`/`ngrambf_v1` are deprecated (marked for v26.2+) in its favor.

**When they fail:** skip indexes need a strong correlation between the primary key and the indexed expression. If a value appears even once in a data block, the whole block must be read — a randomly scattered `visitor_id` gains nothing from any skip index type. Docs order of optimization: data types → strong primary key → materialized views → *then* skip indices. "Data skipping index behavior isn't easily predictable" — always test on real data and verify with `EXPLAIN indexes = 1` + trace logs. `use_skip_indexes = 1` by default; set `0` per query when a filter would match most granules anyway.

## Projections

Projections are additional hidden tables at the part level; the optimizer automatically picks the table requiring the least data read that yields identical results. Since v25.6 multiple projections can combine their indexes for part-level filtering.

```sql
ALTER TABLE hits_UserID_URL
ADD PROJECTION prj_url_userid (SELECT * ORDER BY (URL, UserID));
ALTER TABLE hits_UserID_URL
MATERIALIZE PROJECTION prj_url_userid;   -- mutation; mutations_sync = 1 to wait
```

Without `MATERIALIZE PROJECTION`, a new projection applies only to newly inserted data. Two forms: `ORDER BY` (reorder) and `GROUP BY` (pre-aggregation, similar to a materialized view). Verify use with `EXPLAIN projections = 1` or `SELECT query, projections FROM system.query_log WHERE query_id='...'`.

Projection vs materialized view: projections auto-sync, are queried through the base table, but cannot chain, cannot join, cannot use different TTLs, and are incompatible with lightweight deletes/updates. Both cost storage and a write-twice penalty. Note: docs pages conflict on whether a projection definition may contain a `WHERE` clause (the ALTER PROJECTION reference documents `[WHERE <expr>]`; the concept pages list "no WHERE clauses" as a limitation) — verify against your ClickHouse version. Details and full limitation list: see references. For materialized views, use the `clickhouse-expert:materialized-views` skill.

## JOIN optimization

`join_algorithm` default: `direct,parallel_hash,hash`. Hash-family algorithms load the **right-hand table into RAM** → put the smaller table on the right. Since v24.12 the planner reorders two-table joins automatically (v25.9: 3+ tables) — but docs benchmarks show the effect: larger-table-on-left 56.6 s vs reordered 1.5 s on the same query.

Decision rules (documented):
- **Direct** join (fastest) when the right side is a dictionary or key-value engine (EmbeddedRocksDB, Join engine) — INNER/LEFT ANY, single-column equality key.
- **Full sorting merge** when both tables' physical row order matches the join key (sorting phase is disabled).
- **parallel_hash / hash** when the right table fits in memory.
- **grace_hash / partial_merge / full_sorting_merge** when it doesn't — these spill to disk and are slower.
- `auto`: tries hash first, switches on the fly when the memory limit is violated.

Further levers: filter both sides in `WHERE`/`JOIN ON` (filters are pushed below the join); use `LEFT ANY JOIN` when any single match suffices; `IN` subqueries can beat inner joins (docs: 2.284 s vs 8.209 s); keep `join_use_nulls = 0`; keep to at most 3-4 joins per query — denormalize instead for latency-sensitive workloads. Dictionary alternative: `dictGet('votes_dict', ('UpVotes','DownVotes'), key)` replaced a join and was over twice as fast (1.283 s → 0.551 s) — but dictionaries hold data uncompressed in memory, refresh on `LIFETIME`, and silently deduplicate keys (last value wins).

Distributed: a normal JOIN builds the right table separately on every shard; `GLOBAL JOIN` computes one side once on the initiator and ships it as a temporary table. `distributed_product_mode` (default `deny`) controls distributed subquery products. Full algorithm/settings tables: see references. For sharding, use the `clickhouse-expert:replication-sharding` skill.

## Query cache and query condition cache

**Query cache** — transactionally inconsistent, TTL-based (per-AST, case-insensitive matching), for repeated OLAP reads on slowly changing data:

```sql
SELECT ... SETTINGS use_query_cache = true;           -- default false
-- knobs: query_cache_ttl (default 60 s), query_cache_min_query_duration,
--        query_cache_min_query_runs, query_cache_tag
```
Server section defaults: `max_size_in_bytes` 1 GiB, `max_entries` 1024, `max_entry_size_in_bytes` 1 MiB, `max_entry_size_in_rows` 30M. Not cached by default: non-deterministic functions (`now()`, `dictGet()`, ...), system tables, failed/cancelled queries. Entries are per-user unless `query_cache_share_between_users = true`. Monitor: `system.query_cache`, `QueryCacheHits`/`QueryCacheMisses` in `system.events`, `query_cache_usage` column in `system.query_log`. Purge with `SYSTEM CLEAR QUERY CACHE [TAG 'tag']`.

**Query condition cache** — caches one bit per (filter condition, granule): whether any row matched. Enable per session/query with `use_query_condition_cache`; server sizing `query_condition_cache_size` (default 100 MB ≈ 6.8 trillion rows for one column). Best for repeated selective filters on mostly immutable data. Requires `enable_analyzer` (default since 24.3). Does not survive restarts. Monitor `QueryConditionCacheHits`/`Misses`; clear with `SYSTEM CLEAR QUERY CONDITION CACHE`.

## Useful query-level settings

| Setting | Default | Effect |
|---|---|---|
| `optimize_read_in_order` | `1` | ORDER BY reads MergeTree data in key order |
| `optimize_distinct_in_order` | `1` | DISTINCT optimization when columns prefix the sort key |
| `optimize_functions_to_subcolumns` | `1` | rewrite functions to subcolumn reads |
| `use_skip_indexes` | `1` | apply skip indexes (disable per query if they cost more than they save) |
| `query_plan_optimize_lazy_materialization` | enabled (v25.4+) | defer column reads until needed — docs Top-N example: 219 s → 0.139 s, 40x less data |
| `max_threads` | uses all CPU cores (`system.settings` shows `auto(N)`) | per-query thread count |
| `force_primary_key` / `force_index_by_date` / `force_data_skipping_indices` | `0` / `0` / empty | throw instead of full-scanning |

For `max_rows_to_read`, `max_memory_usage`, external GROUP BY/sort spilling and other resource limits, use the `clickhouse-expert:performance-tuning` skill.

## Profiling deeper

- `system.processes` (= `SHOW PROCESSLIST`): running queries with `elapsed`, `read_rows`, `memory_usage`, `peak_memory_usage`. Node-local — wrap in `clusterAllReplicas` on clusters.
- Sampling profiler → `system.trace_log` (`trace_type`: `Real`, `CPU`, `Memory`, `MemorySample`, ...). Periods: `query_profiler_cpu_time_period_ns` / `query_profiler_real_time_period_ns` (default one sample per second, both timers enabled; settable per server/user/query). Symbolize with `SET allow_introspection_functions = 1` then:
```sql
SELECT count(), arrayStringConcat(arrayMap(x -> concat(demangle(addressToSymbol(x)),
'\n    ', addressToLine(x)), trace), '\n') AS stack
FROM system.trace_log WHERE query_id = '<id>' GROUP BY trace ORDER BY count() DESC
```
Flamegraphs: `flameGraph()` aggregate function → `flamegraph.pl` or speedscope.
- `query_id` links `system.query_log`, `system.query_thread_log` (needs `log_query_threads = 1`), `system.trace_log`, and `system.processes`.
- `clickhouse-benchmark --query "..." -c <concurrency> -i <iterations>` reports QPS, rows/s, MiB/s and latency percentiles (0-99.99%); two `--host`/`--port` pairs give side-by-side comparison with a Student's t-test at `--confidence` level.

## Parallel replicas

Parallel replicas split a single query's granule ranges across replica servers and merge partial results on a coordinator (`enable_parallel_replicas = 1`, `max_parallel_replicas`, `cluster_for_parallel_replicas`). They do NOT help — and can hurt — for complex queries (CTEs/subqueries/JOINs), small queries, `FINAL`, projections, and high-cardinality aggregations. For setup and verification, use the `clickhouse-expert:replication-sharding` skill.

## Common pitfalls (documented anti-patterns)

- **`SELECT *`** — every column is a separate file; select only needed columns to read less data.
- **`FINAL` everywhere** — `FINAL` merges at query time, costing extra compute and memory, and disables parallel replicas. It is acceptable when filtering on primary key columns; otherwise prefer queries that aggregate away unmerged duplicates. `max_final_threads` limits its parallelism.
- **`OPTIMIZE TABLE ... FINAL`** — forces a full merge of all parts, bypassing the ~150 GB safe-merge limit (`max_bytes_to_merge_at_max_space_in_pool`); can cause OOM, giant unmergeable parts, and degraded queries. Rely on background merges; do not confuse with the `FINAL` keyword.
- **`Nullable` columns** — add a hidden UInt8 mask column: more storage, slower evaluation. Use defaults (`y Int8 DEFAULT 0`) when a sentinel value is acceptable. Detect: `SELECT countIf(col IS NULL) FROM t`.
- **High-cardinality GROUP BY** — bound with `max_rows_to_group_by` + `group_by_overflow_mode` (`throw`/`break`/`any`) or spill with `max_bytes_before_external_group_by`; `distributed_aggregation_memory_efficient = 1` (default) for distributed aggregation. Avoid parallel replicas here.
- **Mutations** (`ALTER ... UPDATE/DELETE`) rewrite whole parts — write amplification, inconsistent reads during execution, irreversible. Prefer ReplacingMergeTree/CollapsingMergeTree, lightweight deletes, or partition drops.
- **Skip indexes added blindly** — cost without benefit when the filter matches most blocks (see correlation requirement above).
- Wrong data types: prefer `LowCardinality(String)` under ~10K unique values, smallest integer type that fits, `DateTime` over `DateTime64` when sub-second precision is not needed.

## When to read the references

Read `references/explain-reference.md` for every EXPLAIN form with its full settings tables (defaults) and worked example outputs, including the indexes=1 JSON shape, PIPELINE graphs, and the five-stage execution model.
Read `references/indexes-projections.md` for skip index types/parameters, the function support matrix, ALTER syntax, sizing advice, and full projection syntax, settings, storage strategies, and limitations.
Read `references/join-tuning.md` for all join_algorithm values with build-side/memory/spill characteristics, benchmark numbers, JOIN-related settings, distributed/GLOBAL JOIN, and the dictionary-join pattern.

## Sources

- https://clickhouse.com/docs/guides/best-practices/sparse-primary-indexes
- https://clickhouse.com/docs/primary-indexes
- https://clickhouse.com/docs/parts
- https://clickhouse.com/docs/sql-reference/statements/explain
- https://clickhouse.com/docs/guides/developer/understanding-query-execution-with-the-analyzer
- https://clickhouse.com/docs/optimize/skipping-indexes
- https://clickhouse.com/docs/concepts/features/performance/skip-indexes/skipping-indexes-examples
- https://clickhouse.com/docs/concepts/best-practices/using-data-skipping-indices
- https://clickhouse.com/docs/sql-reference/statements/alter/skipping-index
- https://clickhouse.com/docs/engines/table-engines/mergetree-family/mergetree
- https://clickhouse.com/docs/data-modeling/projections
- https://clickhouse.com/docs/sql-reference/statements/alter/projection
- https://clickhouse.com/docs/optimize/prewhere
- https://clickhouse.com/docs/guides/joining-tables
- https://clickhouse.com/docs/best-practices/minimize-optimize-joins
- https://clickhouse.com/docs/sql-reference/statements/select/join
- https://clickhouse.com/docs/dictionary
- https://clickhouse.com/docs/operations/system-tables/query_log
- https://clickhouse.com/docs/operations/system-tables/processes
- https://clickhouse.com/docs/operations/system-tables/trace_log
- https://clickhouse.com/docs/operations/optimizing-performance/sampling-query-profiler
- https://clickhouse.com/docs/operations/utilities/clickhouse-benchmark
- https://clickhouse.com/docs/knowledgebase/send_logs_level
- https://clickhouse.com/docs/optimize/query-optimization
- https://clickhouse.com/docs/operations/query-cache
- https://clickhouse.com/docs/operations/query-condition-cache
- https://clickhouse.com/docs/operations/settings/query-complexity
- https://clickhouse.com/docs/optimize/lazy-materialization
- https://clickhouse.com/docs/best-practices/avoid-optimize-final
- https://clickhouse.com/docs/concepts/best-practices/avoidnullablecolumns
- https://clickhouse.com/docs/best-practices/choosing-a-primary-key
- https://clickhouse.com/docs/concepts/best-practices/avoid-mutations
- https://clickhouse.com/docs/deployment-guides/parallel-replicas
- https://clickhouse.com/docs/operations/analyzer
