# JOIN tuning — algorithms, settings, distributed joins, dictionary alternative

Contents:
1. join_algorithm values
2. Build side, memory, and disk-spill characteristics
3. Table order and automatic reordering (with benchmarks)
4. Algorithm selection decision trees
5. JOIN-related settings
6. Supported JOIN types (incl. ASOF, PASTE, SEMI/ANTI/ANY)
7. NULL and type semantics
8. Distributed JOINs and GLOBAL JOIN
9. Dictionaries as a JOIN alternative
10. Best-practice checklist

## 1. join_algorithm values

Default value: **`direct,parallel_hash,hash`**.

| Value | Documented description |
|---|---|
| `default` (deprecated) | "Legacy value, please don't use anymore. Same as `direct,hash`" |
| `direct` | Lookup in the right table using rows of the left table as keys. Supports **inner and left** joins with **single-column equality keys only**; right side must be a low-latency key-value store (Dictionary, EmbeddedRocksDB, Join engine). |
| `hash` | "The most generic implementation that supports all combinations of kind and strictness and multiple join keys." Loads the right table into RAM. |
| `parallel_hash` | Splits data into buckets, builds several hash tables concurrently. Right table in RAM; "additional memory usage overhead" but can be faster. |
| `grace_hash` | Multi-phase bucketing with spilling to disk; "performant complex joins while limiting memory use." Tunable via `grace_hash_join_initial_buckets`. |
| `partial_merge` | Sort-merge variant where only the right table is fully sorted; sorts and dumps data to disk. "Optimized for minimizing memory usage ... at the expense of join speed which is quite slow." |
| `full_sorting_merge` | Sort-merge with full sorting of both tables before joining. Supports all JOIN types. |
| `prefer_partial_merge` (deprecated) | Try `partial_merge` if possible, else `hash`. |
| `auto` | `hash` tried first; switches algorithm on the fly if the memory limit is violated. |

## 2. Build side, memory, and disk-spill characteristics

| Algorithm | Build side | In memory? | Spills to disk? | Notes |
|---|---|---|---|---|
| Direct | right table pre-loaded in key-value structure | yes | no | Fastest; join key must equal the dictionary key attribute; INNER/LEFT ANY semantics. |
| Hash | right table | yes | no | Fast when right table fits in memory. |
| Parallel hash | right table | yes | no | Similar, extra memory overhead, often faster. |
| Grace hash | right table initially | partially | yes | Memory-vs-speed control via `grace_hash_join_initial_buckets`. |
| Full sorting merge | sorts both; neither fully loaded | no | yes | If physical row order already matches the join key sort order, "the sorting phase is disabled" — much less memory, faster. |
| Partial merge | sorts both, only right fully sorted | no | yes | Lowest memory, slowest. Builds a min-max index over sorted right-table blocks to skip unneeded blocks. |

## 3. Table order and automatic reordering

The right-hand table is the one loaded into memory for hash-family algorithms — **place the smaller table on the right**. Since **v24.12** the planner automatically places the smaller table on the right for two-table joins; **v25.9** extends this to three or more tables.

Stack Overflow dataset benchmarks from the JOINs guide:

| Query approach | Execution time | Memory |
|---|---|---|
| `ANY INNER JOIN` (implicit join) | 8.209 s | 1.23 GiB |
| Subquery with `IN` clause | 2.284 s | 323.52 MiB |
| JOIN — larger table on left | 56.642 s | — |
| JOIN — reordered | 1.519 s | — |
| JOIN + filter on left | 0.597 s | 249.42 MiB |
| Subquery equivalent | 0.383 s | 250.66 MiB |

## 4. Algorithm selection decision trees (as documented)

Performance-first:
1. Direct JOIN if dictionary-compatible.
2. Full sorting merge if physical row order matches the join key.
3. Parallel/standard hash if the right table fits in memory.
4. Non-memory-bound algorithms (full sorting merge, partial merge, grace hash) if it doesn't.

Memory-first:
1. Full sorting merge if row order matches the key.
2. Grace hash (tuned buckets) or partial merge under memory constraints.

Quick table from the best-practices page: Parallel Hash (default) for small-to-medium right tables that fit in memory; Direct JOIN for dictionaries with INNER/LEFT ANY (fastest point lookups); Full Sorting Merge when both tables are sorted on the join key; Partial Merge for large tables with limited memory (slower); Grace Hash for large datasets with tunable memory.

## 5. JOIN-related settings

| Setting | Default | Meaning |
|---|---|---|
| `join_algorithm` | `direct,parallel_hash,hash` | algorithm preference list |
| `max_rows_in_join` | `0` = unlimited | max hash-table rows for joins |
| `max_bytes_in_join` | `0` = unlimited | max hash-table bytes for joins |
| `join_overflow_mode` | `throw` (general overflow-mode default) | action when join limits hit |
| `join_use_nulls` | `0` | how empty cells are filled; keep `0` to use default values as no-match markers and avoid Nullable overhead |
| `join_any_take_last_row` | `0` | ANY JOIN row selection |
| `join_default_strictness` | — | overrides default join strictness |
| `cross_to_inner_join_rewrite` | `1` | CROSS JOIN rewriting |
| `grace_hash_join_initial_buckets` | (check `system.settings`) | grace-hash memory/speed tradeoff |
| `max_rows_to_transfer` / `max_bytes_to_transfer` / `transfer_overflow_mode` | `0` / `0` / `throw` | limits for data sent to remote servers or temp tables in `GLOBAL IN/JOIN` |

For spilling GROUP BY/ORDER BY instead of joins, and `max_memory_usage`, use the `clickhouse-expert:performance-tuning` skill.

## 6. Supported JOIN types

Standard: `INNER`, `LEFT OUTER`, `RIGHT OUTER`, `FULL OUTER`, `CROSS`, `NATURAL`. Unqualified `JOIN` = `INNER`; `OUTER` optional.

ClickHouse-specific:
- `SEMI JOIN` (LEFT/RIGHT) — allowlist on join keys, no cartesian product.
- `ANTI JOIN` (LEFT/RIGHT) — denylist.
- `ANY JOIN` — partially/completely disables the cartesian product; use when any single match suffices (faster, less memory).
- `ASOF JOIN` — closest-match sequences. The ordered column must be Int, UInt, Float, Date, DateTime or Decimal. Syntax: equality conditions plus exactly one closest-match condition using `>`, `>=`, `<`, `<=`, e.g. `ON table_1.a == table_2.b AND table_2.t <= table_1.t`.
- `PASTE JOIN` — horizontal concatenation; row matching is **positional**, mismatched row counts truncate.

## 7. NULL and type semantics

- Implicit type conversion of join keys for INNER/LEFT/RIGHT/FULL when both sides convert to a common supertype (e.g. UInt16 + UInt8 → Int32).
- "NULL is not equal to any value, including itself" — NULL keys don't match; use `isNotDistinctFrom()` to match NULLs. NaN semantics differ and may match unpredictably across algorithms.
- Analyzer: `LowCardinality` modifiers are discarded in JOIN results (`LowCardinality(T)` joined with `T` → `T`); `Nullable(T)` joined with `T` → `Nullable(T)`.

Reference-page performance notes: JOIN execution "isn't optimized relative to other query stages"; subqueries re-execute with each query (not cached); `IN` may outperform JOIN; dictionaries are preferable for dimension tables.

## 8. Distributed JOINs and GLOBAL JOIN

Two execution approaches:
1. **Normal JOIN** — the query is sent to each shard and the right table is constructed **separately on each remote server**.
2. **GLOBAL JOIN** — the initiator computes one side once and transmits it as a **temporary table** to all remote servers. For LEFT/INNER joins the **right** table is computed; for RIGHT joins the **left** table.

`distributed_product_mode` — default `deny`. Behaviour when queries contain products of distributed tables:
- `deny` — prohibits these subqueries (exception).
- `local` — replaces database/table references with local ones on destination servers.
- `global` — converts `IN`/`JOIN` to `GLOBAL IN`/`GLOBAL JOIN`.
- `allow` — permits these subquery types.

Related distributed settings: `distributed_aggregation_memory_efficient` (default `1`), `distributed_group_by_no_merge` (default `0`; accepts 0/1/2), `distributed_push_down_limit` (default `1` — applies LIMIT on each shard separately). Transfer limits: `max_rows_to_transfer` / `max_bytes_to_transfer` / `transfer_overflow_mode`.

For cluster topology and Distributed tables, use the `clickhouse-expert:replication-sharding` skill.

## 9. Dictionaries as a JOIN alternative

The dictionary-backed direct join is "the fastest join algorithm" when applicable: the to-be-joined right-side data is already in memory as a low-latency key-value structure. Applies to `LEFT ANY` joins where the join key matches the dictionary's primary key.

Or skip the join syntax entirely:
```sql
SELECT dictGet('votes_dict', ('UpVotes', 'DownVotes'), '11227902') AS votes
```
Retrieves multiple attributes in one lookup. Docs measurement: Stack Overflow query 1.283 s (418.44M rows) with a JOIN → 0.551 s (119.64M rows) with dictionary lookups — "over twice as fast".

Limitations:
- **Memory** — dictionaries store data uncompressed in memory; docs example consumed 4 GB per cluster node vs 1.25 GB compressed on disk.
- **Freshness** — `LIFETIME (MIN 600 MAX 900)` refresh cadence means potential staleness.
- **Uniqueness** — dictionaries require a PRIMARY KEY; duplicate keys are silently deduplicated (last loaded value wins). Unsuitable for one-to-many / many-to-many relationships.

For dictionary layouts and sources, use the `clickhouse-expert:dictionaries-udfs` skill.

## 10. Best-practice checklist

- "JOINs are inherently more expensive than querying from a single, denormalized table" — denormalize for real-time/latency-sensitive queries when: tables change infrequently or batch refresh is acceptable; relationships aren't many-to-many or excessively high-cardinality; only specific columns are queried; processing can move upstream.
- Avoid cartesian products: use `ANY` joins when a single match suffices.
- Reduce join input size with filters in `WHERE` or `JOIN ON` — ClickHouse typically pushes filters deep in the plan before JOINs execute.
- Prefer direct joins (dictionary / EmbeddedRocksDB / Join engine) for real-time workloads.
- Sort-merge omits sorting when both tables are already sorted by the join key columns.
- Spilling algorithms (`grace_hash`, `partial_merge`, `full_sorting_merge`) prevent OOM but significantly slow processing.
- Keep `join_use_nulls = 0`.
- Keep JOINs minimal — "avoid exceeding 3-4 joins per query".
- Convert inner joins to `IN` subqueries where possible.
- Benchmark different algorithms on your actual data.
