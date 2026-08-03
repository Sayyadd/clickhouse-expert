---
name: dictionaries-udfs
description: ClickHouse dictionaries and user-defined functions - CREATE DICTIONARY syntax, layout selection (flat, hashed, hashed_array, range_hashed, cache, ssd_cache, direct, ip_trie, polygon, regexp_tree, complex_key variants), sources (ClickHouse, MySQL, PostgreSQL, HTTP, file, executable, MongoDB, Redis), LIFETIME refresh and update_field incremental updates, dictGet/dictGetOrDefault/dictHas lookups, dictionaries as JOIN replacements, system.dictionaries monitoring, SQL UDFs (CREATE FUNCTION lambda) and executable UDFs (XML config, Python/shell scripts). Use when creating a dictionary, choosing a dictionary layout, replacing JOINs with dictGet lookups, enriching data at query or insert time, doing IP/CIDR or geo polygon or regex lookups, or writing custom functions.
---

# ClickHouse Dictionaries and UDFs

Dictionaries are in-memory (mostly) key-value structures refreshed from an external source, queried with the `dictGet` family — the standard way to replace JOINs against dimension tables and enrich rows at query or insert time. UDFs come in two flavors: SQL lambdas (`CREATE FUNCTION`) and executable scripts configured in XML. For query-side JOIN algorithm tuning, use the `clickhouse-expert:query-optimization` skill; for MVs that consume dictionaries, use `clickhouse-expert:materialized-views`.

## CREATE DICTIONARY — full syntax

```sql
CREATE [OR REPLACE] DICTIONARY [IF NOT EXISTS] [db.]dictionary_name [ON CLUSTER cluster]
(
    key1  type1  [DEFAULT | EXPRESSION expr1] [IS_OBJECT_ID],
    key2  type2  [DEFAULT | EXPRESSION expr2],
    attr1 type2  [DEFAULT | EXPRESSION expr3] [HIERARCHICAL|INJECTIVE],
    attr2 type2  [DEFAULT | EXPRESSION expr4] [HIERARCHICAL|INJECTIVE]
)
PRIMARY KEY key1, key2
SOURCE(SOURCE_NAME([param1 value1 ... paramN valueN]))
LAYOUT(LAYOUT_NAME([param_name param_value]))
LIFETIME({MIN min_val MAX max_val | max_val})
SETTINGS(setting_name = setting_value, ...)
COMMENT 'Comment'
```

- Keys: simple **UInt64** key (`PRIMARY KEY Id`) or **composite key** (`PRIMARY KEY field1, field2` — requires a `complex_key_*` layout; a single-element composite key allows String keys).
- Attribute modifiers: `DEFAULT`/`EXPRESSION`, `HIERARCHICAL` (parent key for hierarchies), `INJECTIVE` (enables GROUP BY optimization), `IS_OBJECT_ID` (MongoDB). Attribute types: UInt8-UInt64, Int8-Int64, Float32/64, UUID, Decimal32-256, Date/Date32, DateTime/DateTime64, String, Array.
- XML config files are the alternative definition method — unsupported in ClickHouse Cloud; DDL is recommended.
- `DROP DICTIONARY [IF EXISTS] [db.]name [SYNC]`.

## Layout decision guide

| Layout | Choose when |
|---|---|
| `flat` | UInt64 keys bounded by `max_array_size` (default 500,000); fastest of all; wasteful for sparse keys |
| `hashed` | Any number of UInt64 keys; fastest with few attributes |
| `hashed_array` | **Recommended default** — memory-efficient with many attributes; "tens of millions of keys in practice" |
| `sparse_hashed` | Lower memory than hashed, more CPU; best with a single attribute |
| `complex_key_hashed` / `complex_key_hashed_array` / `complex_key_sparse_hashed` | Composite / String keys; same trade-offs as the simple variants |
| `range_hashed` / `complex_key_range_hashed` | Lookups by key + date/time or numeric range (versioned dimensions, price/discount validity) |
| `cache` / `complex_key_cache` | Dataset exceeds memory; "least effective" layout — need >=99% hit rate; avoid ClickHouse as source (random access) |
| `ssd_cache` / `complex_key_ssd_cache` | Cache semantics with data on SSD + in-memory index |
| `direct` / `complex_key_direct` | Frequently changing or oversized data; queries the source per request; all sources except local files |
| `ip_trie` | IP prefix / CIDR lookups (geolocation, ASN); most specific prefix wins |
| `polygon` | Point-in-polygon / reverse geocoding |
| `regexp_tree` | Hierarchical regex classification (user agents etc.); `dictGet` = deepest match, `dictGetAll` = all matches |
| (marker) `hierarchical` | Parent-child numeric hierarchies via a `HIERARCHICAL` attribute + `dictGetHierarchy`/`dictGetRoot` |

Overview guidance: `flat`, `hashed`, `complex_key_hashed` give the best query performance; cache layouts are cautioned against due to tuning difficulty.

## Sources (overview)

`SOURCE(CLICKHOUSE(...))` (local table, remote host, or `QUERY '...'`), `MYSQL`, `POSTGRESQL` (replica lists with priorities), `HTTP` (url + format + credentials + headers), `FILE` (must live in `user_files` for DDL-created dictionaries), `EXECUTABLE` / `EXECUTABLE_POOL` (XML-config only — DDL creation disabled for security), `MONGODB`, `REDIS`, plus ODBC, Cassandra, YTsaurus, YAMLRegExpTree, Null. Common constraint for DB sources: `table`/`where` cannot be combined with `query`, and one of `table` or `query` is required.

```sql
SOURCE(CLICKHOUSE(QUERY 'SELECT PostId, countIf(VoteTypeId = 2) AS UpVotes,
                         countIf(VoteTypeId = 3) AS DownVotes FROM votes GROUP BY PostId'))
```

## LIFETIME, invalidate_query, update_field

- `LIFETIME(300)` or `LIFETIME(MIN 300 MAX 360)` — refresh interval; MIN/MAX picks a uniformly random moment per cycle to spread source load. "During updates, the old version of a dictionary can still be queried" (only the initial load blocks).
- `LIFETIME(0)` — never auto-update (manual `SYSTEM RELOAD DICTIONARY` still works).
- File sources reload only when the file mtime changes; DB/HTTP sources reload every interval unless optimized:
- `invalidate_query` — reload only if this query's result changed: `SOURCE(ODBC(... invalidate_query 'SELECT update_time FROM dictionary_source where id = 1'))`.
- `update_field 'added_time'` — incremental updates (Flat/Hashed/HashedArray/ComplexKeyHashed): only rows modified since the last update are fetched (WHERE-clause comparison for ClickHouse/MySQL/PostgreSQL/ODBC; query parameter for HTTP; script argument for executable). Place the condition manually with `{condition}` inside a custom `QUERY`. Add `update_lag 15` to re-read a safety window.

## dictGet family

```sql
dictGet('dict_name', attr_names, id_expr)                      -- attr_names: 'a' or ('a','b') -> named Tuple
dictGetOrDefault('dict_name', attr_names, id_expr, default)    -- default instead of configured null_value
dictGetOrNull('dict_name', 'attr_name', id_expr)               -- NULL on miss
dictHas('dict_name', id_expr)                                  -- 1/0
dictGet[Type](...) / dictGet[Type]OrDefault(...)               -- Int8..64, UInt8..64, Float32/64, String,
                                                               -- Date, DateTime, UUID, IPv4, IPv6
-- hierarchical
dictGetHierarchy(dict, key)        -- ancestor chain, Array(UInt64)
dictGetChildren(dict, key)         -- first-level children
dictGetDescendants(dict, key, level)  -- level 0 = unlimited
dictGetRoot(dict, key)             -- topmost ancestor
dictIsIn(dict, child, ancestor)    -- 1/0
-- special layouts
dictGetAll(dict, attrs, key[, limit])   -- regexp_tree: all matches as arrays
dictGetKeys('dict', 'attr', value)      -- reverse lookup: keys whose attribute equals value
```

Key shapes: simple `toUInt64(1)`; composite `('value_for_field1', 42)` (single-element composite accepts `'key'` or `tuple('key')`); range `dictGet('discounts_dict', 'amount', 1, '2022-10-20'::Date)`; ip_trie `toIPv4('202.79.32.10')` or `IPv6StringToNum(...)`. All dictGet functions are non-deterministic; DDL dictionaries are addressed as `<database>.<dict_name>`.

```sql
SELECT dictGet('ext_dict_mult', ('c1','c2'), toUInt64(1));   -- (1,'1') as named Tuple
SELECT dictGetOrDefault('ext_dict_mult', 'c1', toUInt64(999), 0);
```

## Dictionaries as JOIN replacement (documented numbers)

```sql
CREATE DICTIONARY votes_dict
(
  `PostId` UInt64, `UpVotes` UInt32, `DownVotes` UInt32
)
PRIMARY KEY PostId
SOURCE(CLICKHOUSE(QUERY 'SELECT PostId, countIf(VoteTypeId = 2) AS UpVotes, countIf(VoteTypeId = 3) AS DownVotes FROM votes GROUP BY PostId'))
LIFETIME(MIN 600 MAX 900)
LAYOUT(HASHED());

-- JOIN-free rewrite
WITH PostIds AS (SELECT Id FROM posts WHERE Title ILIKE '%SQL%')
SELECT Id, Title,
        dictGet('votes_dict', 'UpVotes', Id) AS UpVotes,
        dictGet('votes_dict', 'DownVotes', Id) AS DownVotes,
        abs(UpVotes - DownVotes) AS Controversial_ratio
FROM posts
WHERE (Id IN (PostIds)) AND (UpVotes > 10) AND (DownVotes > 10)
ORDER BY Controversial_ratio ASC LIMIT 3;
```

Documented results: baseline JOIN 1.283 s / 418.44M rows -> dictionary version 0.551 s / 119.64M rows ("over twice as fast"). Memory cost: the 1.25 GiB compressed votes table needed 4.00 GiB as a dictionary (uncompressed in RAM). Dictionaries also enable the Direct Join algorithm — "ClickHouse's fastest join algorithm" — with "LEFT ANY" joins benefiting most.

Insert-time enrichment via MATERIALIZED column (0.142 s vs 0.763 s query-time aggregation in the docs example):

```sql
CREATE TABLE posts_with_location
(
    `Id` UInt32,
    ...,
    `Location` MATERIALIZED dictGet(users_dict, 'Location', OwnerUserId::'UInt64')
)
ENGINE = MergeTree
ORDER BY (PostTypeId, toDate(CreationDate), CommentCount);
```

Caveats: `dictGet` has no index support and evaluates row-by-row (cannot use PREWHERE to skip granules) — use it on rows surviving initial filtering, not as a filter over the whole table.

## Dictionary as a table

```sql
SELECT * FROM dictionary('new_dictionary');                       -- table function
CREATE TABLE products (product_id UInt64, title String)
ENGINE = Dictionary(products);                                     -- Dictionary engine
```

Use these for raw rows or JOIN right sides where `dictGet` is awkward.

## Monitoring and reload

```sql
SELECT name, status, element_count,
       formatReadableSize(bytes_allocated) AS size,
       query_count, hit_rate, found_rate, last_exception
FROM system.dictionaries;

SYSTEM RELOAD DICTIONARY [ON CLUSTER cluster] dictionary_name;  -- full reload, any state
SYSTEM RELOAD DICTIONARIES [ON CLUSTER cluster];                -- reloads LOADED dictionaries
```

`status` values: `NOT_LOADED`, `LOADED`, `FAILED`, `LOADING`, `LOADED_AND_RELOADING`, `FAILED_AND_RELOADING`, `NOT_EXIST`. Watch `bytes_allocated` (RAM), `hit_rate`/`found_rate` (cache layouts), `last_exception` (load failures).

## SQL UDFs

```sql
CREATE [OR REPLACE] FUNCTION name [ON CLUSTER cluster] AS (parameter0, ...) -> expression;

CREATE FUNCTION linear_equation AS (x, k, b) -> k*x + b;
SELECT number, linear_equation(number, 2, 1) FROM numbers(3);

CREATE FUNCTION parity_str AS (n) -> if(n % 2, 'odd', 'even');

DROP FUNCTION [IF EXISTS] function_name [ON CLUSTER cluster];
```

Restrictions (documented, exception on violation): name must be unique among user-defined AND system functions; recursive functions are not allowed; all variables used must be in the parameter list. The stored definition is visible in `system.functions.create_query`; the expression is inlined into queries.

## Executable UDFs (brief)

Configured in XML/YAML files referenced by `user_defined_executable_functions_config`; scripts live in `user_scripts_path` (default `/var/lib/clickhouse/user_scripts/`). "The command must read arguments from STDIN and must output the result to STDOUT." Mark pure functions `<deterministic>true</deterministic>`. Reload at runtime: `SYSTEM RELOAD FUNCTIONS` / `SYSTEM RELOAD FUNCTION name`.

```xml
<functions>
    <function>
        <type>executable</type>
        <name>test_function_python</name>
        <return_type>String</return_type>
        <argument><type>UInt64</type><name>value</name></argument>
        <format>TabSeparated</format>
        <command>test_function.py</command>
    </function>
</functions>
```

## Common pitfalls

- Executable dictionary sources and executable UDF configs are **XML-only**; DDL creation of executable sources is disabled so DB users cannot run arbitrary binaries.
- Cache layout with a ClickHouse source is discouraged (ClickHouse is optimized for sequential, not random access).
- `flat` throws if any key exceeds `max_array_size` (default 500,000) at load time.
- Range dictionaries: overlapping ranges resolved by `range_lookup_strategy` `'min'` (default) or `'max'`; `NULL` range_max = open range; values must fit in Int64.
- `YAMLRegExpTree` source does not work in ClickHouse Cloud — export to CSV locally and recreate from a table source.
- Dictionary memory is uncompressed: budget ~3-4x the compressed table size (documented 1.25 GiB -> 4 GiB example).
- Missing keys return the configured `null_value` (or the type default), NOT an error — use `dictHas`/`dictGetOrNull` when absence matters.

## When to read the references

Read `references/layouts-sources.md` for every layout with full parameters and defaults (flat, hashed family, hashed_array, range_hashed with lookup-strategy examples, cache/ssd_cache, direct, ip_trie, polygon, regexp_tree, hierarchical) and every source with parameter tables (ClickHouse, MySQL, PostgreSQL, HTTP, file, executable, executable pool, MongoDB, Redis).
Read `references/executable-udfs.md` for the complete 17-parameter executable UDF config table and the full Python/shell/JSONEachRow/parameterized worked examples.

## Sources

- https://clickhouse.com/docs/sql-reference/statements/create/dictionary
- https://clickhouse.com/docs/reference/statements/create/dictionary/attributes
- https://clickhouse.com/docs/reference/statements/create/dictionary/layouts/overview
- https://clickhouse.com/docs/reference/statements/create/dictionary/lifetime
- https://clickhouse.com/docs/reference/statements/create/dictionary/sources/overview
- https://clickhouse.com/docs/sql-reference/functions/ext-dict-functions
- https://clickhouse.com/docs/dictionary
- https://clickhouse.com/docs/concepts/features/dictionaries/best-practices
- https://clickhouse.com/docs/operations/system-tables/dictionaries
- https://clickhouse.com/docs/sql-reference/table-functions/dictionary
- https://clickhouse.com/docs/engines/table-engines/special/dictionary
- https://clickhouse.com/docs/sql-reference/statements/create/function
- https://clickhouse.com/docs/sql-reference/functions/udf
- https://clickhouse.com/docs/sql-reference/statements/system
