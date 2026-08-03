# Refreshable materialized views — full reference

Contents:
1. Full syntax and schedule semantics
2. Refresh settings
3. APPEND vs REPLACE
4. DEPENDS ON rules
5. Replicated-database coordination
6. SYSTEM commands and ALTER ... MODIFY REFRESH
7. system.view_refreshes column reference
8. Worked examples
9. When refreshable vs incremental

## 1. Full syntax and schedule semantics

```sql
CREATE MATERIALIZED VIEW [IF NOT EXISTS] [db.]table_name [ON CLUSTER cluster]
REFRESH [EVERY|AFTER interval [OFFSET interval]]
[RANDOMIZE FOR interval]
[DEPENDS ON [db.]name [, [db.]name [, ...]]]
[SETTINGS name = value [, name = value [, ...]]]
[APPEND]
[TO[db.]name] [(columns)] [ENGINE = engine]
[EMPTY]
[DEFINER = { user | CURRENT_USER }] [SQL SECURITY { DEFINER | NONE }]
AS SELECT ...
[COMMENT 'comment']
```

Interval grammar: `number SECOND|MINUTE|HOUR|DAY|WEEK|MONTH|YEAR`. "The REFRESH clause must specify at least one of EVERY, AFTER, or DEPENDS ON."

Schedule examples (documented):

```sql
REFRESH EVERY 1 DAY
REFRESH EVERY 1 MONTH OFFSET 5 DAY 2 HOUR
REFRESH EVERY 30 MINUTE
REFRESH AFTER 30 MINUTE
REFRESH EVERY 1 WEEK 2 DAYS
REFRESH EVERY 1 DAY OFFSET 2 HOUR RANDOMIZE FOR 1 HOUR
```

Semantics:
- **EVERY** — aligned to calendar/clock time (`EVERY 1 DAY` runs at midnight UTC). `OFFSET` shifts the scheduled time.
- **AFTER** — T after the previous refresh **completes**; no time-of-day alignment. `OFFSET` with `AFTER` is a syntax error.
- **RANDOMIZE FOR interval** — random jitter; `EVERY 1 DAY OFFSET 2 HOUR RANDOMIZE FOR 1 HOUR` runs between 01:30 and 02:30.
- **EMPTY** — skip the initial refresh (normally the first refresh starts immediately after creation); first refresh happens at the next scheduled time.
- At most one refresh runs at a time per view. If a refresh overruns its interval (2-minute query on `EVERY 1 MINUTE`), the effective period stretches; there is no backlog of missed refreshes.
- The refresh query may read the view being refreshed and sees the pre-refresh data.
- No SELECT restrictions: table functions (e.g. `url()`), views, `UNION`, `JOIN` all allowed.
- No insert trigger: source-table inserts do not propagate until the next refresh.

## 2. Refresh settings (`REFRESH ... SETTINGS`)

Distinct from regular query settings:

| Setting | Meaning | Default |
|---|---|---|
| `refresh_retries` | Retries if the refresh query fails; `0` = none, `-1` = infinite | `2` |
| `refresh_retry_initial_backoff_ms` | Delay before the first retry | `100` |
| `refresh_retry_max_backoff_ms` | Cap on exponential retry backoff | `60000` |
| `all_replicas` | Replicated DB + APPEND: `1` = every replica refreshes independently; `0` = one replica refreshes. Cannot be changed after creation | `false` |

## 3. APPEND vs REPLACE

- **REPLACE (default)**: each refresh **atomically replaces** the target's previous contents. Use for current-state / lookup caching; discards stale data entirely.
- **APPEND**: each refresh inserts rows without deleting existing ones — the insert is NOT atomic ("just like a regular `INSERT INTO ... SELECT`"). Use for historical accumulation and point-in-time snapshots.
- `APPEND` cannot be added or removed after creation via ALTER.

## 4. DEPENDS ON rules

- Synchronizes refreshes: the dependent view starts only after all listed dependencies finish their refreshes.
- `REFRESH DEPENDS ON dep` without EVERY/AFTER == `REFRESH AFTER 0 SECOND DEPENDS ON dep`.
- Only works **between refreshable materialized views**.
- If a dependency uses `TO <table>`, list the **view name**, not the target table name.
- A regular table, non-refreshable view, or typo in the list means the view **never refreshes** — state `MissingDependencies` in `system.view_refreshes`.
- Dependencies can be changed/removed via `ALTER ... MODIFY REFRESH`.
- Circular dependencies are allowed and documented as useful.

## 5. Replicated-database coordination

- In a `Replicated` database, replicas coordinate through Keeper so only one performs each scheduled refresh (znode path from `default_replica_path`).
- Use `ReplicatedMergeTree` targets so all replicas see the refreshed data.
- APPEND mode may disable coordination with `SETTINGS all_replicas = 1`; non-APPEND mode supports only coordinated refreshing.

## 6. SYSTEM commands and ALTER ... MODIFY REFRESH

```sql
SYSTEM STOP VIEW [db.]name     -- disable periodic refresh + cancel any running refresh
SYSTEM STOP VIEWS              -- all refreshable views
SYSTEM START VIEW [db.]name    -- re-enable (no immediate refresh triggered)
SYSTEM START VIEWS
SYSTEM REFRESH VIEW [db.]name  -- immediate out-of-schedule refresh
SYSTEM WAIT VIEW [db.]name     -- wait for the running refresh; errors if the latest failed
                               -- ("useful for waiting for initial refresh after creating a view")
SYSTEM CANCEL VIEW [db.]name   -- interrupt the refresh in progress on this replica
```

```sql
ALTER TABLE [db.]name MODIFY REFRESH EVERY|AFTER ... [RANDOMIZE FOR ...] [DEPENDS ON ...] [SETTINGS ...]
```

- The schedule (`EVERY` or `AFTER`) is mandatory; the statement **replaces ALL refresh parameters at once** — anything omitted resets to defaults (settings) or is removed (dependencies, randomization). To change only settings, repeat the existing schedule.
- `ALTER TABLE ... MODIFY SETTING refresh_retries = ...` is NOT supported — use `MODIFY REFRESH`.
- Adding/removing `APPEND` and changing `all_replicas` are not supported after creation.

## 7. system.view_refreshes

| Column | Type | Description |
|---|---|---|
| `database` / `view` / `uuid` | String / String / UUID | Identity (uuid for Atomic databases) |
| `status` | String | Current refresh state (observed values include `Scheduled`, `MissingDependencies`) |
| `last_success_time` | Nullable(DateTime) | Start of the latest successful refresh; NULL if none since startup/creation |
| `last_success_duration_ms` | Nullable(UInt64) | Duration of the latest refresh |
| `last_refresh_time` | Nullable(DateTime) | Latest attempt finished (or started if running/unknown) |
| `last_refresh_replica` | String | Replica that made the current/previous attempt (when coordination is enabled) |
| `next_refresh_time` | Nullable(DateTime) | Next scheduled start |
| `exception` | String | Error from the previous failed attempt |
| `retry` | UInt64 | Failed attempts so far for the current refresh |
| `progress` | Nullable(Float64) | 0..1 for the running/most recent refresh |
| `read_rows` / `read_bytes` | Nullable(UInt64) | Read volume of current/most recent refresh |
| `total_rows` | Nullable(UInt64) | Estimated rows to read |
| `written_rows` / `written_bytes` | Nullable(UInt64) | Write volume |

```sql
SELECT database, view, status, last_success_time, last_refresh_time, next_refresh_time,
       read_rows, written_rows
FROM system.view_refreshes;
```

## 8. Worked examples

Basic + manual refresh + reschedule:

```sql
CREATE MATERIALIZED VIEW table_name_mv
REFRESH EVERY 1 MINUTE TO table_name AS
SELECT ...;

SYSTEM REFRESH VIEW table_name_mv;

ALTER TABLE table_name_mv MODIFY REFRESH EVERY 30 SECONDS;
```

APPEND snapshots (point-in-time history every 10 seconds):

```sql
CREATE MATERIALIZED VIEW events_snapshot_mv
REFRESH EVERY 10 SECOND APPEND TO events_snapshot
AS SELECT
    now() AS ts,
    uuid,
    sum(count) AS count
FROM events
GROUP BY ALL;
```

Batch denormalization (Stack Overflow posts + postlinks, hourly):

```sql
CREATE MATERIALIZED VIEW posts_with_links_mv
REFRESH EVERY 1 HOUR TO posts_with_links AS
SELECT
    posts.*,
    arrayMap(p -> (p.1, p.2), arrayFilter(p -> p.3 = 'Linked' AND p.2 != 0, Related)) AS LinkedPosts,
    arrayMap(p -> (p.1, p.2), arrayFilter(p -> p.3 = 'Duplicate' AND p.2 != 0, Related)) AS DuplicatePosts
FROM posts
LEFT JOIN (
    SELECT PostId, groupArray((CreationDate, RelatedPostId, LinkTypeId)) AS Related
    FROM postlinks
    GROUP BY PostId
) AS postlinks ON posts_types_codecs_ordered.Id = postlinks.PostId;
```

Complex multi-JOIN summary (IMDb actors, per minute):

```sql
CREATE TABLE imdb.actor_summary
(
    `id` UInt32, `name` String, `num_movies` UInt16, `avg_rank` Float32,
    `unique_genres` UInt16, `uniq_directors` UInt16, `updated_at` DateTime
)
ENGINE = MergeTree
ORDER BY num_movies;

CREATE MATERIALIZED VIEW imdb.actor_summary_mv
REFRESH EVERY 1 MINUTE TO imdb.actor_summary AS
SELECT
    id,
    any(actor_name) AS name,
    uniqExact(movie_id) AS num_movies,
    avg(rank) AS avg_rank,
    uniqExact(genre) AS unique_genres,
    uniqExact(director_name) AS uniq_directors,
    max(created_at) AS updated_at
FROM
(
    SELECT
        imdb.actors.id AS id,
        concat(imdb.actors.first_name, ' ', imdb.actors.last_name) AS actor_name,
        imdb.movies.id AS movie_id,
        imdb.movies.rank AS rank,
        genre,
        concat(imdb.directors.first_name, ' ', imdb.directors.last_name) AS director_name,
        created_at
    FROM imdb.actors
    INNER JOIN imdb.roles ON imdb.roles.actor_id = imdb.actors.id
    LEFT JOIN imdb.movies ON imdb.movies.id = imdb.roles.movie_id
    LEFT JOIN imdb.genres ON imdb.genres.movie_id = imdb.movies.id
    LEFT JOIN imdb.movie_directors ON imdb.movie_directors.movie_id = imdb.movies.id
    LEFT JOIN imdb.directors ON imdb.directors.id = imdb.movie_directors.director_id
)
GROUP BY id
ORDER BY num_movies DESC;
```

## 9. When refreshable vs incremental

Refreshable is the right choice when (documented list): complex joins incompatible with the incremental approach; periodic rebuilds suffice instead of real-time; batch denormalization; view dependencies replacing scheduled workflows / DAG tools like dbt. Scaling note: "incremental materialized views typically scale much better ... especially in cases where an aggregate over a single table needs to be performed."

Performance cautions: schedule resource-heavy queries carefully; query runtime must be quick relative to the interval; complex refreshes can impact caches/CPU/memory cluster-wide; unbounded result growth degrades over time.

Sources: https://clickhouse.com/docs/sql-reference/statements/create/view , https://clickhouse.com/docs/materialized-view/refreshable-materialized-view , https://clickhouse.com/docs/best-practices/use-materialized-views , https://clickhouse.com/docs/operations/system-tables/view_refreshes , https://clickhouse.com/docs/sql-reference/statements/system , https://clickhouse.com/docs/sql-reference/statements/alter/view
