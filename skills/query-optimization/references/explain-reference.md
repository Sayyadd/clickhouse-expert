# EXPLAIN reference — all forms, settings, and how to read the output

Contents:
1. Syntax and execution model
2. Settings per EXPLAIN type (with defaults)
3. EXPLAIN AST
4. EXPLAIN QUERY TREE (before/after analyzer passes)
5. EXPLAIN PLAN (basic, header=1, actions=1)
6. EXPLAIN PLAN indexes = 1 — verifying index usage
7. EXPLAIN projections = 1
8. EXPLAIN PIPELINE
9. EXPLAIN ESTIMATE
10. EXPLAIN ANALYZE, WHATIF, TABLE OVERRIDE
11. Output formats (pretty, JSON)

## 1. Syntax and execution model

```sql
EXPLAIN [AST | SYNTAX | QUERY TREE | PLAN | PIPELINE | ANALYZE | ESTIMATE | TABLE OVERRIDE | WHATIF] [setting = value, ...]
    [
      SELECT ... |
      tableFunction(...) [COLUMNS (...)] [ORDER BY ...] [PARTITION BY ...] [PRIMARY KEY] [SAMPLE BY ...] [TTL ...]
    ]
    [FORMAT ...]
```

Five-stage execution model and the EXPLAIN form that exposes each stage:

1. **Parser** — query text → AST → `EXPLAIN AST`
2. **Analyzer** — AST → query tree with resolved identifiers/types/aliases/storage → `EXPLAIN QUERY TREE`
3. **Planner** — builds the query plan → `EXPLAIN PLAN`
4. **Query pipeline** — graph of processors → `EXPLAIN PIPELINE`
5. **Executor** — physically runs the pipeline (different executors for SELECT, INSERT, INSERT SELECT)

## 2. Settings per EXPLAIN type (documented defaults)

| Type | Setting | Default | Meaning |
|---|---|---|---|
| AST | `graph` | `0` | render as DOT graph description language |
| SYNTAX | `oneline` | `0` | single-line output |
| SYNTAX | `run_query_tree_passes` | `0` | run analyzer passes before printing |
| SYNTAX | `query_tree_passes` | — | pass count when `run_query_tree_passes` enabled |
| QUERY TREE | `run_passes` | `1` | run analyzer passes |
| QUERY TREE | `dump_passes` | `0` | list the passes executed |
| QUERY TREE | `passes` | `-1` (= all) | number of passes to run |
| QUERY TREE | `dump_tree` | `1` | print the tree |
| QUERY TREE | `dump_ast` | `0` | also print the AST |
| PLAN | `optimize` | `1` | apply plan optimizations |
| PLAN | `header` | `0` | print output header of each step |
| PLAN | `description` | `1` | print step descriptions |
| PLAN | `indexes` | `0` | show index usage per stage |
| PLAN | `projections` | `0` | show projections analyzed/chosen |
| PLAN | `actions` | `1` | show detailed step actions |
| PLAN | `sorting` | `0` | show sorting details |
| PLAN | `json` | `0` | JSON output |
| PLAN | `compact` | `1` | compact printing |
| PLAN | `pretty` | `1` | pretty printing |
| PLAN | `distributed` | `0` | distributed plan details |
| PLAN | `keep_logical_steps` | `0` | keep logical steps in output |
| PIPELINE | `header` | `0` | print header per processor |
| PIPELINE | `graph` | `0` | DOT graph output |
| PIPELINE | `compact` | `1` | compact graph |
| PIPELINE | `compact_repeated_processor_chains` | `0` | collapse repeated chains |
| ANALYZE | `processors` | `0` | per-processor time distribution |

`EXPLAIN ANALYZE` accepts PLAN's display options, **executes the query**, and annotates the plan with runtime metrics: rows/bytes flowing through steps, elapsed time per stage with percentage share, and parallelism (average/maximum threads).

## 3. EXPLAIN AST

```sql
EXPLAIN AST SELECT min(timestamp), max(timestamp) FROM session_events;
```
```
SelectWithUnionQuery (children 1)
 ExpressionList (children 1)
  SelectQuery (children 2)
   ExpressionList (children 2)
    Function min (alias minimum_date) (children 1)
     ExpressionList (children 1)
      Identifier timestamp
    Function max (alias maximum_date) (children 1)
     ExpressionList (children 1)
      Identifier timestamp
   TablesInSelectQuery (children 1)
    TablesInSelectQueryElement (children 1)
     TableExpression (children 1)
      TableIdentifier session_events
```
Supports all query types (not just SELECT).

## 4. EXPLAIN QUERY TREE — before/after analyzer passes

Before passes (`passes=0`): identifiers are unresolved `IDENTIFIER` nodes, functions carry no types.
After passes (`passes=20` or default `run_passes=1`):

```
QUERY id: 0
 PROJECTION COLUMNS
  minimum_date DateTime
  maximum_date DateTime
 PROJECTION
  LIST id: 1, nodes: 2
   FUNCTION id: 2, function_name: min, function_type: aggregate, result_type: DateTime
    ARGUMENTS
     LIST id: 3, nodes: 1
      COLUMN id: 4, column_name: timestamp, result_type: DateTime, source_id: 5
   FUNCTION id: 6, function_name: max, function_type: aggregate, result_type: DateTime
    ARGUMENTS
     LIST id: 7, nodes: 1
      COLUMN id: 4, column_name: timestamp, result_type: DateTime, source_id: 5
 JOIN TREE
  TABLE id: 5, alias: __table1, table_name: default.session_events
```

Reading it: after passes, identifiers become `COLUMN` nodes with resolved `result_type`, functions carry `function_type` (aggregate vs ordinary), and the join tree resolves to a real table with alias.

## 5. EXPLAIN PLAN

Basic:
```
Expression ((Projection + Before ORDER BY))
 Aggregating
  Expression (Before GROUP BY)
   ReadFromMergeTree (default.session_events)
```

`header=1` adds the column set produced by each step (name + type per column).

`actions=1` exposes aggregation keys/functions and, on `ReadFromMergeTree`, the read details:
```
    ReadFromMergeTree (default.session_events)
    ReadType: Default
    Parts: 1
    Granules: 1
```
`actions=1` output also shows which predicates were moved to PREWHERE — the standard way to verify automatic PREWHERE movement.

## 6. EXPLAIN PLAN indexes = 1 — verifying index usage

```sql
EXPLAIN indexes = 1 SELECT * FROM table WHERE y >= 1 AND z != 1;
```

JSON-shaped `Indexes` array (same fields appear in the text output):

```json
"Indexes": [
  {
    "Type": "Partition Min-Max",
    "Keys": ["y"],
    "Condition": "(y in [1, +inf))",
    "Parts": 4/5,
    "Granules": 11/12
  },
  {
    "Type": "Partition",
    "Keys": ["y", "bitAnd(z, 3)"],
    "Condition": "and((bitAnd(z, 3) not in [1, 1]), and((y in [1, +inf)), (bitAnd(z, 3) not in [1, 1])))",
    "Parts": 3/4,
    "Granules": 10/11
  },
  {
    "Type": "PrimaryKey",
    "Keys": ["x", "y"],
    "Condition": "and((x in [11, +inf)), (y in [1, +inf)))",
    "Parts": 2/3,
    "Granules": 6/10,
    "Search Algorithm": "generic exclusion search"
  },
  {
    "Type": "Skip",
    "Name": "t_minmax",
    "Description": "minmax GRANULARITY 2",
    "Parts": 1/2,
    "Granules": 2/6
  }
]
```

How to read it:
- Index types appear **in application order**: `Partition Min-Max` → `Partition` → `PrimaryKey` → `Skip` (one entry per skip index). Each stage narrows the previous stage's output.
- `Parts: a/b`, `Granules: a/b` = *a selected out of b candidates entering this stage*. `Granules: 1076/1083` on `PrimaryKey` means the primary index eliminated almost nothing — the filter column is probably not an effective (prefix of the) sort key.
- `Search Algorithm` on `PrimaryKey`: `binary search` (filter on leading key column) vs `generic exclusion search` (filter on a later key column) — a direct signal about key-order fit.
- `Skip` entries carry `Name` + `Description` (index type + GRANULARITY), confirming which skip index fired and how much it pruned.

Good outcome example from the docs (filter on first key column of an 8.87M-row table):
```
Indexes:
  PrimaryKey
    Keys:
      UserID
    Condition: (UserID in [749927693, 749927693])
    Parts: 1/1
    Granules: 1/1083
```

## 7. EXPLAIN projections = 1

```sql
EXPLAIN projections = 1
SELECT * FROM page_views WHERE region = 'us_west' AND user_id = 107;
```
Displays which projections were analyzed, their filtering conditions, pruned part counts, and data reduction achieved. Cross-check after execution with:
```sql
SELECT query, projections FROM system.query_log WHERE query_id = '<your_query_id>';
```

## 8. EXPLAIN PIPELINE

```sql
EXPLAIN PIPELINE SELECT sum(number) FROM numbers_mt(100000) GROUP BY number % 4;
```
```
(Union)
(Expression)
ExpressionTransform
  (Expression)
  ExpressionTransform
    (Aggregating)
    Resize 2 → 1
      AggregatingTransform × 2
        (Expression)
        ExpressionTransform × 2
          (SettingQuotaAndLimits)
            (ReadFromStorage)
            NumbersRange × 2 0 → 1
```

MergeTree read example:
```
(Expression)
ExpressionTransform × 2
 (Aggregating)
 Resize 1 → 2
  AggregatingTransform
   (Expression)
   ExpressionTransform
    (ReadFromMergeTree)
    MergeTreeSelect(pool: PrefetchedReadPool, algorithm: Thread) 0 → 1
```

Reading the pipeline: parenthesized names = query plan steps; plain names = individual processors; `× N` = N parallel streams; `Resize a → b` = stream-count change; multiple `MergeTreeSelect` nodes = parallel reads. `graph=1 ... FORMAT TSV` emits DOT (`digraph { ... }`) for rendering; `graph=1, compact=0` expands every processor individually.

## 9. EXPLAIN ESTIMATE

Estimated rows, marks and parts to read for MergeTree tables:

```sql
CREATE TABLE ttt (i Int64) ENGINE = MergeTree() ORDER BY i
SETTINGS index_granularity = 16, write_final_mark = 0;
INSERT INTO ttt SELECT number FROM numbers(128);
OPTIMIZE TABLE ttt;

EXPLAIN ESTIMATE SELECT * FROM ttt;
```
```
┌─database─┬─table─┬─parts─┬─rows─┬─marks─┐
│ default  │ ttt   │     1 │  128 │     8 │
└──────────┴───────┴───────┴──────┴───────┘
```

## 10. EXPLAIN ANALYZE, WHATIF, TABLE OVERRIDE

- **ANALYZE** — executes the query; annotates the plan with I/O statistics, per-stage elapsed time with percentage share, and thread parallelism. Add `processors = 1` for per-processor time distribution.
- **WHATIF** — estimates the benefit of a hypothetical skip index using empirical (in-memory), statistical (column stats), or applicability-only estimation; supports combined index analysis.
- **TABLE OVERRIDE** — validates table override schemas for table functions.

## 11. Output formats

- **Pretty output** is the default in v26.7+: line-drawing characters and SQL-like notation. Join symbols: `⋈` inner, `⟕` left, `⟖` right, `⟗` full, `⋉` left semi, `⋊` right semi, `×` cross.
- **JSON** (`json = 1` on PLAN): nodes carry `Node Type`, `Node Id`, `Plans`, plus optional `Description`, `Header`, `Indexes`, `Projections`, `Expression` depending on the other settings.
