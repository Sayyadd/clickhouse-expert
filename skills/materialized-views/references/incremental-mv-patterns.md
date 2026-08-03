# Incremental MV patterns — full worked examples

Contents:
1. Lookup-table MV (alternate ordering key)
2. JOIN in an MV — full badges/users demo
3. Source-substitution demo (mvw1 vs mvw2) and the optimized JOIN
4. UNION ALL workaround — one MV per branch
5. Cascading MVs (monthly -> yearly) and many-to-one
6. CTEs inside MVs
7. parallel_view_processing experiment
8. AggregatingMergeTree engine-page MV example

## 1. Lookup-table MV (alternate ordering key)

Problem: `comments` is ordered by `PostId`, but queries filter on `UserId`. Build a minimal MV ordered by the alternative key and use it as a subquery filter.

```sql
CREATE TABLE comments
(
    `Id` UInt32, `PostId` UInt32, `Score` UInt16, `Text` String,
    `CreationDate` DateTime64(3, 'UTC'), `UserId` Int32,
    `UserDisplayName` LowCardinality(String)
)
ENGINE = MergeTree
ORDER BY PostId;

CREATE TABLE comments_posts_users (
  PostId UInt32,
  UserId Int32
) ENGINE = MergeTree ORDER BY UserId;

CREATE TABLE comments_null AS comments ENGINE = Null;

CREATE MATERIALIZED VIEW comments_posts_users_mv TO comments_posts_users AS
SELECT PostId, UserId FROM comments_null;

INSERT INTO comments_null SELECT * FROM comments;

-- accelerated query
SELECT avg(Score)
FROM comments
WHERE PostId IN (
        SELECT PostId
        FROM comments_posts_users
        WHERE UserId = 8592047
) AND UserId = 8592047;
```

## 2. JOIN in an MV — full badges/users demo

```sql
CREATE TABLE badges
(
    `Id` UInt32, `UserId` Int32, `Name` LowCardinality(String),
    `Date` DateTime64(3, 'UTC'),
    `Class` Enum8('Gold' = 1, 'Silver' = 2, 'Bronze' = 3),
    `TagBased` Bool
)
ENGINE = MergeTree ORDER BY UserId;

CREATE TABLE users
(
    `Id` Int32, `Reputation` UInt32, `CreationDate` DateTime64(3, 'UTC'),
    `DisplayName` LowCardinality(String), `LastAccessDate` DateTime64(3, 'UTC'),
    `Location` LowCardinality(String), `Views` UInt32, `UpVotes` UInt32, `DownVotes` UInt32
)
ENGINE = MergeTree ORDER BY Id;

INSERT INTO users
SELECT * FROM s3('https://datasets-documentation.s3.eu-west-3.amazonaws.com/stackoverflow/parquet/users.parquet');

CREATE TABLE daily_badges_by_user
(
    Day Date, UserId Int32, DisplayName LowCardinality(String),
    Gold UInt32, Silver UInt32, Bronze UInt32
)
ENGINE = SummingMergeTree
ORDER BY (DisplayName, UserId, Day);

CREATE MATERIALIZED VIEW daily_badges_by_user_mv TO daily_badges_by_user AS
SELECT
    toDate(Date) AS Day,
    b.UserId,
    u.DisplayName,
    countIf(Class = 'Gold') AS Gold,
    countIf(Class = 'Silver') AS Silver,
    countIf(Class = 'Bronze') AS Bronze
FROM badges AS b
LEFT JOIN users AS u ON b.UserId = u.Id
GROUP BY Day, b.UserId, u.DisplayName;

INSERT INTO badges SELECT *
FROM s3('https://datasets-documentation.s3.eu-west-3.amazonaws.com/stackoverflow/parquet/badges.parquet');

SELECT * FROM daily_badges_by_user FINAL WHERE DisplayName = 'gingerwizard';
```

Demonstrating that the right side never triggers the view: insert a badge for an unknown user, then create the user — the target stays empty until badges (the left table) receives another insert:

```sql
INSERT INTO badges VALUES (53505059, 23923286, 'Good Answer', now(), 'Bronze', 0);
INSERT INTO users  VALUES (23923286, 1, now(), 'brand_new_user', now(), 'UK', 1, 1, 0);

SELECT * FROM daily_badges_by_user FINAL WHERE DisplayName = 'brand_new_user';  -- 0 rows

INSERT INTO badges VALUES (53505060, 23923286, 'Teacher', now(), 'Bronze', 0);
SELECT * FROM daily_badges_by_user FINAL WHERE DisplayName = 'brand_new_user';  -- now visible
```

Consequence of rule 2 (join evaluated at insert time): dimension rows must exist before fact inserts or you get unmatched rows/nulls in the target.

## 3. Source-substitution demo and the optimized JOIN

When the MV runs, the source-table reference in its query is replaced by **only the inserted block**:

```sql
CREATE TABLE t0 (`c0` Int) ENGINE = Memory;
CREATE TABLE mvw1_inner (`c0` Int) ENGINE = Memory;
CREATE TABLE mvw2_inner (`c0` Int) ENGINE = Memory;

CREATE VIEW vt0 AS SELECT * FROM t0;

CREATE MATERIALIZED VIEW mvw1 TO mvw1_inner
AS SELECT count(*) AS c0
    FROM t0
    LEFT JOIN ( SELECT * FROM t0 ) AS x ON t0.c0 = x.c0;

CREATE MATERIALIZED VIEW mvw2 TO mvw2_inner
AS SELECT count(*) AS c0
    FROM t0
    LEFT JOIN vt0 ON t0.c0 = vt0.c0;

INSERT INTO t0 VALUES (1),(2),(3);
INSERT INTO t0 VALUES (1),(2),(3),(4),(5);

SELECT * FROM mvw1;   -- subquery sees only the inserted rows
SELECT * FROM mvw2;   -- the view vt0 pulls the WHOLE table -> different results
```

Optimization pattern — filter the right-side dimension table by ids present in the inserted block:

```sql
CREATE MATERIALIZED VIEW mvw1 TO mvw1_target_table AS
SELECT t0.id, t0.value, t1.description
FROM t0
JOIN (SELECT * FROM t1 WHERE t1.id IN (SELECT id FROM t0)) AS t1
ON t0.id = t1.id;
```

Applied to badges/users (users ~ 90M rows), single-row insert latency dropped from ~7.5 s to ~0.58 s because only the newly inserted UserIds are looked up via the dimension table's ordering key:

```sql
CREATE MATERIALIZED VIEW daily_badges_by_user_mv TO daily_badges_by_user
AS SELECT
    toDate(Date) AS Day, b.UserId, u.DisplayName,
    countIf(Class = 'Gold') AS Gold,
    countIf(Class = 'Silver') AS Silver,
    countIf(Class = 'Bronze') AS Bronze
FROM badges AS b
LEFT JOIN
(
    SELECT Id, DisplayName
    FROM users
    WHERE Id IN (SELECT UserId FROM badges)
) AS u ON b.UserId = u.Id
GROUP BY Day, b.UserId, u.DisplayName;
```

## 4. UNION ALL workaround — one MV per branch

`UNION ALL` inside one MV definition is not reliably supported. Shared target mixing `AggregateFunction` and `SimpleAggregateFunction`:

```sql
CREATE TABLE user_activity
(
    `UserId` String,
    `last_description` AggregateFunction(argMax, String, DateTime64(3, 'UTC')),
    `activity_type` AggregateFunction(argMax, String, DateTime64(3, 'UTC')),
    `last_activity` SimpleAggregateFunction(max, DateTime64(3, 'UTC'))
)
ENGINE = AggregatingMergeTree
ORDER BY UserId;

CREATE MATERIALIZED VIEW comment_activity_mv TO user_activity AS
SELECT
    UserId,
    argMaxState(Text, CreationDate) AS last_description,
    argMaxState('comment', CreationDate) AS activity_type,
    max(CreationDate) AS last_activity
FROM stackoverflow.comments
GROUP BY UserId;

CREATE MATERIALIZED VIEW badges_activity_mv TO user_activity AS
SELECT
    UserId,
    argMaxState(Name, Date) AS last_description,
    argMaxState('badge', Date) AS activity_type,
    max(Date) AS last_activity
FROM stackoverflow.badges
GROUP BY UserId;
```

Read with `-Merge`:

```sql
SELECT
    UserId,
    argMaxMerge(last_description) AS description,
    argMaxMerge(activity_type) AS activity_type,
    max(last_activity) AS last_activity
FROM user_activity
WHERE UserId = '2936484'
GROUP BY UserId;
```

Each view triggers independently on its own source table; inserts into either `comments` or `badges` update the shared target.

## 5. Cascading MVs and many-to-one

Chained flow — data inserted into `hourly_data` (Null engine) is forwarded to `monthly_aggregated_data` by MV1, and MV1's output block is forwarded to `year_aggregated_data` by MV2. Reminder: cascaded views receive "the inserted block, not the final result in your table."

```sql
CREATE TABLE analytics.hourly_data
(
    `domain_name` String, `event_time` DateTime, `count_views` UInt64
)
ENGINE = Null;

CREATE TABLE analytics.monthly_aggregated_data
(
    `domain_name` String, `month` Date, `sumCountViews` AggregateFunction(sum, UInt64)
)
ENGINE = AggregatingMergeTree
ORDER BY (domain_name, month);

CREATE MATERIALIZED VIEW analytics.monthly_aggregated_data_mv
TO analytics.monthly_aggregated_data
AS SELECT
    toDate(toStartOfMonth(event_time)) AS month,
    domain_name,
    sumState(count_views) AS sumCountViews
FROM analytics.hourly_data
GROUP BY domain_name, month;

CREATE TABLE analytics.year_aggregated_data
(
    `domain_name` String, `year` UInt16, `sumCountViews` UInt64
)
ENGINE = SummingMergeTree()
ORDER BY (domain_name, year);

CREATE MATERIALIZED VIEW analytics.year_aggregated_data_mv
TO analytics.year_aggregated_data
AS SELECT
    toYear(toStartOfYear(month)) AS year,
    domain_name,
    sumMerge(sumCountViews) AS sumCountViews    -- -Merge on the -State column upstream
FROM analytics.monthly_aggregated_data
GROUP BY domain_name, year;

INSERT INTO analytics.hourly_data (domain_name, event_time, count_views)
VALUES ('clickhouse.com', '2019-01-01 10:00:00', 1),
       ('clickhouse.com', '2019-02-02 00:00:00', 2),
       ('clickhouse.com', '2019-02-01 00:00:00', 3),
       ('clickhouse.com', '2020-01-01 00:00:00', 6);

SELECT * FROM analytics.hourly_data;                 -- 0 rows: Null engine discards raw data
SELECT month, domain_name, sumMerge(sumCountViews) AS sumCountViews
FROM analytics.monthly_aggregated_data GROUP BY domain_name, month;
```

Many-to-one — two source tables feeding one target; pad the other measure with `0` so columns align by name:

```sql
CREATE TABLE analytics.daily_overview
(
    `on_date` Date, `domain_name` String,
    `impressions` SimpleAggregateFunction(sum, UInt64),
    `clicks` SimpleAggregateFunction(sum, UInt64)
) ENGINE = AggregatingMergeTree ORDER BY (on_date, domain_name);

CREATE MATERIALIZED VIEW analytics.daily_impressions_mv TO analytics.daily_overview AS
SELECT toDate(event_time) AS on_date, domain_name,
       count() AS impressions,
       0 clicks         ---<<<--- if you omit this, it will be the same 0
FROM analytics.impressions
GROUP BY toDate(event_time) AS on_date, domain_name;

CREATE MATERIALIZED VIEW analytics.daily_clicks_mv TO analytics.daily_overview AS
SELECT toDate(event_time) AS on_date, domain_name,
       count() AS clicks,
       0 impressions
FROM analytics.clicks
GROUP BY toDate(event_time) AS on_date, domain_name;

SELECT on_date, domain_name, sum(impressions) AS impressions, sum(clicks) AS clicks
FROM analytics.daily_overview GROUP BY on_date, domain_name;
```

## 6. CTEs inside MVs

CTEs are inlined during optimization, never materialized; a CTE referencing an external table re-executes on every insert. Safe usage — CTE over the primary source only:

```sql
CREATE TABLE daily_post_activity
(
    Day Date,
    PostType String,
    PostsCreated SimpleAggregateFunction(sum, UInt64),
    AvgScore AggregateFunction(avg, Int32),
    TotalViews SimpleAggregateFunction(sum, UInt64)
)
ENGINE = AggregatingMergeTree
ORDER BY (Day, PostType);

CREATE MATERIALIZED VIEW daily_post_activity_mv TO daily_post_activity AS
WITH filtered_posts AS (
    SELECT toDate(CreationDate) AS Day, PostTypeId, Score, ViewCount
    FROM posts
    WHERE Score > 0 AND PostTypeId IN (1, 2)  -- Question or Answer
)
SELECT
    Day,
    CASE PostTypeId WHEN 1 THEN 'Question' WHEN 2 THEN 'Answer' END AS PostType,
    count() AS PostsCreated,
    avgState(Score) AS AvgScore,
    sum(ViewCount) AS TotalViews
FROM filtered_posts
GROUP BY Day, PostTypeId;
```

Read with `avgMerge(AvgScore)` + `sum(...)` grouped by Day, PostType.

## 7. parallel_view_processing experiment

Default `0`: MVs run sequentially in uuid order (verify with `SELECT name, uuid FROM system.tables WHERE name IN ('mv_1','mv_2','mv_3') ORDER BY uuid ASC`). With three MVs each doing `sleep(1)`:

```sql
CREATE TABLE source (`message` String) ENGINE = MergeTree ORDER BY tuple();
CREATE TABLE target (`message` String, `from` String, `now` DateTime64(9), `sleep` UInt8)
ENGINE = MergeTree ORDER BY tuple();

CREATE MATERIALIZED VIEW mv_1 TO target AS
SELECT message, 'mv1' AS from, now64(9) as now, sleep(1) as sleep FROM source;
-- mv_2, mv_3 identical with their own labels

INSERT INTO source VALUES ('test');                     -- ~3.8 s sequential

TRUNCATE target;
SET parallel_view_processing = 1;
INSERT INTO source VALUES ('test');                     -- ~1.6 s parallel

SELECT message, from, now FROM target ORDER BY now ASC; -- arrival order no longer guaranteed
```

Enable when views are independent and insert throughput matters; keep disabled for chained views, ordered execution, or deterministic debugging. Trade-off: "All Materialized Views are executed simultaneously, increasing CPU and memory usage."

## 8. AggregatingMergeTree engine-page MV example

```sql
CREATE TABLE test.visits
(
    StartDate DateTime64 NOT NULL,
    CounterID UInt64,
    Sign Nullable(Int32),
    UserID Nullable(Int32)
) ENGINE = MergeTree ORDER BY (StartDate, CounterID);

CREATE TABLE test.agg_visits (
    StartDate DateTime64 NOT NULL,
    CounterID UInt64,
    Visits AggregateFunction(sum, Nullable(Int32)),
    Users AggregateFunction(uniq, Nullable(Int32))
)
ENGINE = AggregatingMergeTree() ORDER BY (StartDate, CounterID);

CREATE MATERIALIZED VIEW test.visits_mv TO test.agg_visits
AS SELECT
    StartDate, CounterID,
    sumState(Sign) AS Visits,
    uniqState(UserID) AS Users
FROM test.visits
GROUP BY StartDate, CounterID;

INSERT INTO test.visits (StartDate, CounterID, Sign, UserID)
VALUES (1667446031000, 1, 3, 4), (1667446031000, 1, 6, 3);

SELECT StartDate, sumMerge(Visits) AS Visits, uniqMerge(Users) AS Users
FROM test.visits_mv GROUP BY StartDate ORDER BY StartDate;
```

SummingMergeTree reminder (engine page): summation may be incomplete across parts, so read with `sum()` + `GROUP BY`; columns of `AggregateFunction` type inside a SummingMergeTree behave as in AggregatingMergeTree.

Sources: https://clickhouse.com/docs/materialized-view/incremental-materialized-view , https://clickhouse.com/docs/guides/developer/cascading-materialized-views , https://clickhouse.com/docs/engines/table-engines/mergetree-family/aggregatingmergetree , https://clickhouse.com/docs/engines/table-engines/mergetree-family/summingmergetree
