# Docker and tgz Installation Reference

Contents:
1. Docker basics and requirements
2. Image tags and CPU requirements
3. Volumes and persistence
4. Environment variables and security defaults
5. Networking
6. Non-root and root operation
7. Init scripts and custom config
8. Linux capabilities
9. Client access
10. tgz-archive installation
11. clickhouse-local quick reference

## 1. Docker basics and requirements

```bash
docker pull clickhouse/clickhouse-server
docker run -d --name some-clickhouse-server \
  --ulimit nofile=262144:262144 \
  clickhouse/clickhouse-server
```

`--ulimit nofile=262144:262144` is REQUIRED for proper operation. By default the server runs as
the `default` user without authentication. Exposed ports: 8123 (HTTP), 9000 (native protocol).

## 2. Image tags and CPU requirements

| Tag | Meaning |
|---|---|
| `latest` | Most recent stable release |
| `22.2` | Latest release of that branch |
| `22.2.3.5` | Exact version |
| `head` | Latest default-branch commit build |
| `*-alpine` | Alpine-based variant of any tag |

Keeper image used by the official cluster examples: `clickhouse/clickhouse-keeper:latest-alpine`.

CPU requirements: amd64 image "requires support for the x86-64-v3 microarchitecture level (AVX2,
BMI1, BMI2, F16C, FMA, LZCNT, MOVBE, XSAVE)"; arm64 requires ARMv8.2-A (or ARMv8.3-A with
Load-Acquire RCpc) — verified on Graviton >= 2. Ubuntu-based images from 24.11+ use
`ubuntu:22.04` → require Docker >= 20.10.10.

## 3. Volumes and persistence

```bash
docker run -d \
  -v "$PWD/ch_data:/var/lib/clickhouse/" \
  -v "$PWD/ch_logs:/var/log/clickhouse-server/" \
  --name some-clickhouse-server \
  --ulimit nofile=262144:262144 \
  clickhouse/clickhouse-server
```

Mount points:

| Path | Purpose |
|---|---|
| `/var/lib/clickhouse/` | Data storage |
| `/var/log/clickhouse-server/` | Server logs |
| `/etc/clickhouse-server/config.d/*.xml` | Server config adjustments |
| `/etc/clickhouse-server/users.d/*.xml` | User settings |
| `/docker-entrypoint-initdb.d/` | Init scripts (`*.sql`, `*.sql.gz`, `*.sh`), run alphabetically |

## 4. Environment variables and security defaults

| Variable | Purpose |
|---|---|
| `CLICKHOUSE_DB` | Database to create on startup |
| `CLICKHOUSE_USER` | Custom username (replaces default) |
| `CLICKHOUSE_PASSWORD` | Password for that user |
| `CLICKHOUSE_DEFAULT_ACCESS_MANAGEMENT` | Enable SQL access management |
| `CLICKHOUSE_SKIP_USER_SETUP` | Disable default-user network restrictions (insecure) |
| `CLICKHOUSE_RUN_AS_ROOT` | Run the server as root |

Security default: the `default` user has network access DISABLED unless one of
`CLICKHOUSE_USER`, `CLICKHOUSE_PASSWORD`, or `CLICKHOUSE_DEFAULT_ACCESS_MANAGEMENT` is set;
`CLICKHOUSE_SKIP_USER_SETUP=1` overrides this insecurely.

```bash
docker run --rm \
  -e CLICKHOUSE_DB=my_database \
  -e CLICKHOUSE_USER=username \
  -e CLICKHOUSE_PASSWORD=password \
  -e CLICKHOUSE_DEFAULT_ACCESS_MANAGEMENT=1 \
  -p 9000:9000/tcp \
  clickhouse/clickhouse-server
```

## 5. Networking

```bash
# Port mapping
docker run -d -p 18123:8123 -p 19000:9000 \
  -e CLICKHOUSE_PASSWORD=changeme \
  --name some-clickhouse-server \
  --ulimit nofile=262144:262144 \
  clickhouse/clickhouse-server

# Host networking (default user then works for localhost requests only)
docker run -d --network=host \
  --name some-clickhouse-server \
  --ulimit nofile=262144:262144 \
  clickhouse/clickhouse-server
```

## 6. Non-root and root operation

```bash
# Non-root (mounted directories must be owned by the specified user)
docker run --rm --user "${UID}:${GID}" \
  --name some-clickhouse-server \
  --ulimit nofile=262144:262144 \
  -v "$PWD/logs/clickhouse:/var/log/clickhouse-server" \
  -v "$PWD/data/clickhouse:/var/lib/clickhouse" \
  clickhouse/clickhouse-server

# As root (when user-namespacing is enabled)
docker run --rm -e CLICKHOUSE_RUN_AS_ROOT=1 \
  --name clickhouse-server-userns \
  -v "$PWD/logs/clickhouse:/var/log/clickhouse-server" \
  -v "$PWD/data/clickhouse:/var/lib/clickhouse" \
  clickhouse/clickhouse-server
```

## 7. Init scripts and custom config

`/docker-entrypoint-initdb.d/init-db.sh`:

```bash
#!/bin/bash
set -e

clickhouse client -n <<-EOSQL
    CREATE DATABASE docker;
    CREATE TABLE docker.docker (x Int32) ENGINE = MergeTree
    ORDER BY ();
EOSQL
```

Full custom config:

```bash
docker run -d \
  --name some-clickhouse-server \
  --ulimit nofile=262144:262144 \
  -v /path/to/config.xml:/etc/clickhouse-server/config.xml \
  clickhouse/clickhouse-server
```

(Prefer mounting into `config.d/` for incremental changes.)

## 8. Linux capabilities (optional advanced features)

```bash
docker run -d \
  --cap-add=SYS_NICE --cap-add=NET_ADMIN --cap-add=IPC_LOCK \
  --name some-clickhouse-server \
  --ulimit nofile=262144:262144 \
  clickhouse/clickhouse-server
```

## 9. Client access

```bash
docker exec -it some-clickhouse-server clickhouse-client
echo "SELECT 'Hello, ClickHouse!'" | curl 'http://localhost:8123/?query=' -s --data-binary @-
docker stop some-clickhouse-server
docker rm some-clickhouse-server
```

## 10. tgz-archive installation (other Linux, macOS)

Detect latest version and architecture:

```bash
LATEST_VERSION=$(curl -s https://raw.githubusercontent.com/ClickHouse/ClickHouse/master/utils/list-versions/version_date.tsv | \
    grep -Eo '[0-9]+\.[0-9]+\.[0-9]+\.[0-9]+' | sort -V -r | head -n 1)
export LATEST_VERSION

case $(uname -m) in
  x86_64) ARCH=amd64 ;;
  aarch64) ARCH=arm64 ;;
  *) echo "Unknown architecture $(uname -m)"; exit 1 ;;
esac
```

Download:

```bash
for PKG in clickhouse-common-static clickhouse-common-static-dbg clickhouse-server clickhouse-client clickhouse-keeper
do
  curl -fO "https://packages.clickhouse.com/tgz/stable/$PKG-$LATEST_VERSION-${ARCH}.tgz" \
    || curl -fO "https://packages.clickhouse.com/tgz/stable/$PKG-$LATEST_VERSION.tgz"
done
```

Then extract each archive and run its `doinst.sh` install script; the server package additionally
performs startup configuration and starts the service. (The exact extraction command lines are
not reproduced verbatim in the docs notes — see
https://clickhouse.com/docs/get-started/setup/self-managed/other-linux for the current commands.)

## 11. clickhouse-local quick reference

Serverless SQL over local/remote files (ships with clickhouse-client; "not suitable for serving
end users or applications"):

```bash
./clickhouse local -q "SELECT * FROM 'reviews.tsv'"
./clickhouse local -q "SELECT count() FROM s3('https://.../house_0.parquet')"
clickhouse-local --copy < data.json > data.csv
echo -e "1,2\n3,4" | clickhouse-local --structure "a Int64, b Int64" \
    --input-format "CSV" --query "SELECT * FROM table"
```

Key args: `-S/--structure`, `--input-format` (TSV default), `-F/--file` (stdin default),
`-q/--query`, `--queries-file`, `-f/--output-format` (TSV default), `-N/--table`,
`-d/--database` (`_local` default), `-c/--config-file`, `-n/--multiquery`. Globs supported
(`'reviews*.jsonl'`, `'review_{1..3}.csv'`). Security: `SYSTEM START LISTEN` listeners are
unauthenticated by default — bind only to loopback unless auth is configured.

Sources: https://clickhouse.com/docs/get-started/setup/self-managed/docker ·
https://clickhouse.com/docs/install/docker ·
https://clickhouse.com/docs/get-started/setup/self-managed/other-linux ·
https://clickhouse.com/docs/concepts/features/tools-and-utilities/clickhouse-local
