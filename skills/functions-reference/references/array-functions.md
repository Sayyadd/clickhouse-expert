# Array, lambda, map, and tuple functions (deep reference)

Contents:
1. [Higher-order functions and lambdas](#1-higher-order-functions-and-lambdas)
2. [arrayReduce: aggregates inside a row](#2-arrayreduce-aggregates-inside-a-row)
3. [Membership, access, slicing](#3-membership-access-slicing)
4. [Structural transforms](#4-structural-transforms)
5. [Enumeration and differences](#5-enumeration-and-differences)
6. [Sorting](#6-sorting)
7. [arrayJoin function vs ARRAY JOIN clause](#7-arrayjoin-function-vs-array-join-clause)
8. [Map functions](#8-map-functions)
9. [Tuple functions](#9-tuple-functions)
10. [Splitting and merging strings](#10-splitting-and-merging-strings)

## 1. Higher-order functions and lambdas

Lambda syntax: `x -> expr`; multiple parameters `(x, y) -> expr`. Higher-order array functions
take the lambda **first**, then one or more equal-length arrays (extra arrays supply the extra
lambda parameters position-wise).

```sql
SELECT arrayMap(x -> (x + 2), [1, 2, 3]);                    -- [3,4,5]
SELECT arrayMap((x, y) -> (x, y), [1,2,3], [4,5,6]);         -- [(1,4),(2,5),(3,6)]
SELECT arrayFilter(x -> x LIKE '%World%', ['Hello','abc World']);  -- ['abc World']
SELECT arrayExists(x, y -> x = y, [1,2,3], [0,0,0]);         -- 0
SELECT arrayAll(x, y -> x = y, [1,2,3], [1,2,3]);            -- 1
SELECT arrayCount(x -> (x % 2), groupArray(number)) FROM numbers(10);  -- 5
SELECT arrayFirst(x, y -> x = y, ['a','b','c'], ['c','b','a']);        -- b
SELECT arraySum([1,2,3,4]);                                  -- 10
SELECT arrayCumSum([1,1,1,1]);                               -- [1,2,3,4]
SELECT arrayCumSum(x -> x * 2, [1,2,3]);                     -- [2,6,12]
```

Other lambda-capable functions: `arrayFirstIndex`, `arrayFirstOrNull`, `arrayLast`,
`arrayLastIndex`, `arrayLastOrNull`, `arrayFill`, `arrayReverseFill`, `arraySplit`,
`arrayReverseSplit`, `arrayFold`, `arrayMin`, `arrayMax`, `arrayAvg`, `arrayProduct`,
`arrayCumSumNonNegative`, `arrayReverseSort`, `arrayPartialSort`, `arrayPartialReverseSort`.

## 2. arrayReduce: aggregates inside a row

```sql
arrayReduce(agg_name_string, arr1[, arr2, ...])
SELECT arrayReduce('max', [1, 2, 3]);                       -- 3
SELECT arrayReduce('uniqUpTo(3)', [1,2,3,4,5,6,7,8,9,10]);  -- 4  (parametric form as string)
```

Also `arrayReduceInRanges(agg, ranges, arr...)`. This is the standard way to apply `sum`, `avg`,
`uniqExact`, `quantile(0.9)` etc. **within a row**, complementing `groupArray` which builds
arrays **across rows**. Pattern: `arrayReduce('avg', groupArray(x))` ≡ `avg(x)` — but
`groupArray` + `arrayMap`/`arrayFilter`/`arraySort` + `arrayReduce` enables ordered/positional
per-group logic plain aggregates cannot do.

## 3. Membership, access, slicing

```sql
has(arr, elem)       SELECT has([1,2,3], 2);           -- 1
hasAll(arr, subset)  SELECT hasAll([1,2,3], [2,3]);    -- 1
hasAny(arr, other)   SELECT hasAny([1,2,3], [3,4,5]);  -- 1
indexOf(arr, x)      SELECT indexOf([10,20,30], 20);   -- 2  (1-based; 0 if absent)

arrayElement(arr, n)   -- alias arr[n]; 1-based; negative n counts from the end
SELECT arrayElement([1,2,3], -1);          -- 3
arrayElementOrNull(arr, n)
arraySlice(arr, offset[, length])
SELECT arraySlice([1,2,NULL,4,5], 2, 3);   -- [2,NULL,4]
```

## 4. Structural transforms

```sql
arrayZip([1,2],[3,4])                 -- [(1,3),(2,4)]
arrayConcat([1,2],[3,4],[5,6])        -- [1,2,3,4,5,6]
arrayFlatten([[[1]],[[2],[3]]])       -- [1,2,3]
arrayCompact([1,1,nan,nan,2,3,3,3])   -- [1,nan,2,3]   (consecutive dedup)
arrayDistinct([1,2,2,3,1])            -- [1,2,3]
arrayReverse([1,2,3])                 -- [3,2,1]
arrayPushBack(['a'],'b')              -- ['a','b']; also arrayPushFront/PopBack/PopFront
arrayResize / arrayRemove / arrayRotateLeft / arrayShiftLeft / arrayShingles
arrayStringConcat(['Hello','World'], ' ')   -- 'Hello World'
range(5)          -- [0,1,2,3,4]
range(1, 5)       -- [1,2,3,4]
range(1, 10, 2)   -- [1,3,5,7,9]
```

Set-like helpers: `arrayIntersect`, `arrayExcept`, `arrayUnionAll`, `arrayJaccardIndex`.
Analytics helpers: `arrayTopK`, `arrayBottomK`, `arrayUniq`, `arrayRandomSample`,
`arrayDotProduct`, `arrayROCAUC`, `arrayAUCPR`.

## 5. Enumeration and differences

```sql
arrayDifference([1,2,3,4])        -- [0,1,1,1]  (first element always 0)
arrayEnumerate(['a','b','c'])     -- [1,2,3]    (positions; pairs with ARRAY JOIN)
arrayEnumerateUniq([10,20,10,30]) -- [1,1,2,1]  (occurrence index among equal values)
-- also arrayEnumerateDense, arrayEnumerateDenseRanked, arrayEnumerateUniqRanked
```

`arrayEnumerateUniq` is the standard trick for de-duplicating or ranking within an exploded
nested structure after ARRAY JOIN.

## 6. Sorting

```sql
arraySort([5,9,1,3])              -- [1,3,5,9]
arraySort((x) -> -x, [5,9,1,3])   -- [9,5,3,1]  (sort by lambda key)
arraySort([f,] arr, arr1, ...)    -- extra arrays supply lambda args (sort one array by another)
arrayReverseSort, arrayPartialSort, arrayPartialReverseSort, arrayShuffle, arrayPartialShuffle
```

## 7. arrayJoin function vs ARRAY JOIN clause

`arrayJoin(arr)` is a special function (neither per-row nor aggregate): it unfolds each row into
one row per array element; other columns are duplicated.

Documented behaviors:

- Empty arrays produce **no** output rows — wrap with `emptyArrayToSingle()` to emit a default.
- It affects all query sections including WHERE: a subquery returning one row can still produce
  multiple result rows because filtering applies after unfolding.
- Common-subexpression elimination collapses identical `arrayJoin` expressions used more than
  once — results can silently disappear. Workaround: perturb one occurrence
  (`arrayJoin(arraySort(arr))`, `arrayJoin(arrayConcat(arr, []))`).
- `arrayJoin` is always executed; short-circuit evaluation does not apply.
- To unfold several parallel arrays in lockstep, either combine `arrayZip()` + `arrayJoin()`
  (tuple approach) or use the `ARRAY JOIN` clause, which the docs describe as the superior tool
  for synchronously unfolding multiple same-length arrays (clause grammar in the
  `clickhouse-expert:sql-dialect` skill).

## 8. Map functions

```sql
map('key1', 1, 'key2', 2)                       -- build a Map; access via m['key']
mapFromArrays(['a','b','c'], [1,2,3])           -- {'a':1,'b':2,'c':3}
mapKeys(m) / mapValues(m)
mapContainsKey(m, k)   -- alias mapContains     mapContainsValue(m, v)
mapContainsKeyLike(m, 'a%') / mapExtractKeyLike(m, 'a%')  -- pattern-matched keys
mapApply((k, v) -> (k, v * 2), map('k1',1,'k2',2))   -- {'k1':2,'k2':4}
mapFilter((k, v) -> v > 1, map('k1',1,'k2',2))       -- {'k2':2}
mapExists / mapAll                              -- lambda predicates over (k, v)
mapAdd(map(1,1), map(1,1))                      -- {1:2}
mapSubtract(map(1,1), map(1,1))                 -- {1:0}
mapUpdate(map('key1',0,'key3',0), map('key1',10,'key2',10))  -- {'key3':0,'key1':10,'key2':10}
mapConcat(map('k1','v1'), map('k2','v2'))       -- first value wins on duplicate keys
mapPopulateSeries(map(1,10, 5,20), 6)           -- {1:10,2:0,3:0,4:0,5:20,6:0}
mapSort((k, v) -> v, map('k1',3,'k2',1,'k3',2)) -- {'k2':1,'k3':2,'k1':3}
extractKeyValuePairs('name:neymar, age:31 team:psg')
-- {'name':'neymar','age':'31','team':'psg'}; optional delimiters/quoting args;
-- extractKeyValuePairsWithEscaping variant
```

For aggregating Map columns across rows see the `-Map` combinator, covered in this
skill's aggregates and combinators deep-dive (listed in SKILL.md).

## 9. Tuple functions

```sql
tuple(1, 2)                            -- zero execution cost
tupleElement((1,'hello'), 2)           -- 'hello'; index (1-based, negative OK), name, or default
(1,'hello').2                          -- dot-syntax equivalent
untuple(t)                             -- expands tuple elements into separate columns
tupleToNameValuePairs(tuple(1593 AS user_ID, 2502 AS session_ID))
tupleHammingDistance((1,2,3),(3,2,1))  -- 2
tuplePlus((1,2),(2,3))                 -- (3,5);  tupleMinus, tupleMultiply, tupleDivide
tupleNegate((1,2))                     -- (-1,-2)
tupleIntDiv((15,10,5),(5,5,5))         -- (3,2,1)  (throws on zero division)
tupleModulo((15,10,5),(5,3,2))         -- (0,1,1)
tupleConcat((1,2), ('a',), (true,false))
```

## 10. Splitting and merging strings

```sql
splitByChar(',', '1,2,3,abcde')            -- ['1','2','3','abcde']
splitByString(', ', '1, 2 3, 4,5, abcde')  -- ['1','2 3','4,5','abcde']
splitByRegexp('', 'abcde')                 -- ['a','b','c','d','e']
splitByWhitespace('  1!  a,  b.  ')        -- ['1!','a,','b.']
splitByNonAlpha('user@domain.com')         -- ['user','domain','com']
alphaTokens('abca1abc')                    -- ['abca','abc']
arrayStringConcat(['12/05/2021','12:50:00'], ' ')
ngrams('ClickHouse', 3)                    -- ['Cli','lic','ick','ckH','kHo','Hou','ous','use']
tokens('abc def', 'ngrams', 3)             -- tokenizers: splitByNonAlpha, splitByString,
                                           -- asciiCJK, ngrams, sparseGrams, array
extractAllGroupsVertical(s, regexp)        -- per-match groups: [['Server','nginx'], ...]
```

`max_substrings > 0` limits the returned element count; the setting
`splitby_max_substrings_includes_remaining_string` controls whether the remainder is appended as
the last element (default 0).

Sources: https://clickhouse.com/docs/sql-reference/functions/array-functions,
https://clickhouse.com/docs/sql-reference/functions/array-join,
https://clickhouse.com/docs/sql-reference/functions/tuple-map-functions,
https://clickhouse.com/docs/sql-reference/functions/tuple-functions,
https://clickhouse.com/docs/sql-reference/functions/splitting-merging-functions
