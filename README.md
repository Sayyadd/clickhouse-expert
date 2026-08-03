# ClickHouse Expert — Claude Code Plugin

A comprehensive ClickHouse expert for [Claude Code](https://code.claude.com): one specialist agent backed by 16 deep skills, built by systematically mining the official [ClickHouse documentation](https://clickhouse.com/docs). Every skill contains real, runnable SQL/XML/CLI examples with source links back to the docs.

## Installation

From any computer with Claude Code, run inside a Claude Code session:

```
/plugin marketplace add Sayyadd/clickhouse-expert
/plugin install clickhouse-expert@clickhouse-expert
/reload-plugins
```

Non-interactive (CLI) equivalent:

```bash
claude plugin marketplace add Sayyadd/clickhouse-expert
claude plugin install clickhouse-expert@clickhouse-expert   # add --scope project to share via .claude/settings.json
```

Try it without installing (from a local clone):

```bash
git clone https://github.com/Sayyadd/clickhouse-expert.git
claude --plugin-dir ./clickhouse-expert
```

## What's inside

### Agent

`clickhouse-expert` — a senior ClickHouse engineer persona that routes work through the skill library, verifies its own changes against a live server (`EXPLAIN`, `system.query_log`, `system.parts`, …), respects version differences, and refuses to run destructive operations without confirmation. Mention it with `@` or let Claude auto-delegate ClickHouse tasks to it. The agent uses `model: inherit`, so it follows whatever model your session runs on — pair it with a capable model for best results.

### Skills (16)

| Skill | Covers |
|---|---|
| `schema-design` | MergeTree family selection, ORDER BY/PRIMARY KEY design, partitioning, data types, codecs, TTL at design time |
| `query-optimization` | EXPLAIN toolkit, sparse index mechanics, skip indexes, projections, PREWHERE, JOIN algorithms, profiling, query cache |
| `sql-dialect` | ClickHouse SQL vs standard SQL: SELECT clauses, JOIN types, CTEs, ALTER/other statements, operators, query parameters |
| `functions-reference` | Function-family map with deep dives: date/time, arrays and lambdas, JSON, aggregates, combinators, window functions |
| `data-ingestion` | Insert batching, async inserts, dedup, formats (CSV/JSON/Parquet/…), table functions, Kafka and S3Queue pipelines |
| `materialized-views` | Incremental MV semantics and pitfalls, AggregatingMergeTree patterns, refreshable MVs |
| `dictionaries-udfs` | Dictionary layouts/sources/lifetimes, dictGet family, dictionaries as JOIN replacement, SQL and executable UDFs |
| `replication-sharding` | ReplicatedMergeTree, ClickHouse Keeper, cluster XML, Distributed engine, ON CLUSTER DDL, parallel replicas |
| `operations-monitoring` | Config system, system tables catalog, Prometheus and /dashboard endpoints, troubleshooting playbooks, storage policies |
| `performance-tuning` | Memory limits and overcommit, spill-to-disk, background pools and merges, caches, concurrency, OS tips |
| `security-access` | RBAC (users/roles/grants), row policies, quotas, settings profiles, LDAP/Kerberos/TLS, encryption at rest |
| `backup-restore` | BACKUP/RESTORE grammar, destinations (Disk/S3/Azure), incremental backups, monitoring, replicated-table caveats |
| `data-management` | Mutations, lightweight DELETE, TTL lifecycle, partition operations, post-hoc deduplication |
| `migrations` | Migration playbooks from PostgreSQL, MySQL, Snowflake, BigQuery, Redshift; type mappings; CDC dedup patterns |
| `clients-integrations` | clickhouse-client, HTTP interface, language clients (Python/Go/Java/JS/Rust/C#), chDB, clickhouse-local, BI tools, dbt |
| `deployment` | Installation, production config layout, cluster topologies with full XML, sizing, ClickHouse Cloud, upgrades |

Each skill is a lean `SKILL.md` entrypoint plus `references/` files with parameter tables, full syntax grammars, and worked examples — loaded only when needed (progressive disclosure).

## Usage examples

```
> Design a ClickHouse schema for 2B events/day with per-customer dashboards
> Why is this query slow? [paste query]  — the agent will demand EXPLAIN evidence
> Set up a Kafka → ClickHouse pipeline with error handling
> Plan our migration from PostgreSQL to ClickHouse
> My replica is stuck in read-only mode, help
```

Skills also work standalone in any session (without the agent): type `/clickhouse-expert:` and pick one, or just ask a ClickHouse question and Claude will load the matching skill.

## Grounding and accuracy

- Content was produced by reading the official ClickHouse documentation topic by topic; every skill ends with a `## Sources` section listing the exact docs URLs it was built from.
- Where the docs state different defaults on different pages (it happens), the skill says so explicitly and shows the `system.settings` / `system.merge_tree_settings` query to check your own server instead of asserting a value.
- Anything the research could not verify was either omitted or clearly marked as unverified.
- ClickHouse moves fast: treat version-sensitive details (new types, refreshable MVs, parallel replicas, lightweight updates) as candidates for a quick `SELECT version()`-aware check, which the agent does by default.

## Repository layout

```
.claude-plugin/
  plugin.json          # plugin manifest
  marketplace.json     # lets this repo act as its own marketplace
agents/
  clickhouse-expert.md # the agent definition
skills/
  <16 skill directories, each with SKILL.md + references/>
```

## License

MIT — see [LICENSE](LICENSE).
