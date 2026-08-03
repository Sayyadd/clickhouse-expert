# HTTP interface - headers, parameters, sessions, handlers

Contents:

1. [Endpoints, ports, embedded UIs](#1-endpoints-ports-embedded-uis)
2. [Sending queries](#2-sending-queries)
3. [Authentication](#3-authentication)
4. [X-ClickHouse-* headers](#4-x-clickhouse--headers)
5. [URL parameters](#5-url-parameters)
6. [Compression](#6-compression)
7. [Sessions, progress, buffering](#7-sessions-progress-buffering)
8. [Roles](#8-roles)
9. [Parameterized queries](#9-parameterized-queries)
10. [Error handling - the HTTP 200 caveat](#10-error-handling---the-http-200-caveat)
11. [Custom HTTP handlers](#11-custom-http-handlers)

---

## 1. Endpoints, ports, embedded UIs

- HTTP **8123**, HTTPS **8443** by default.
- Health check: `GET /` or `GET /ping` returns `Ok.`
- Web UI at `http://localhost:8123/play`.
- Other browser UIs served by the server (from the interfaces overview): `/dashboard` (Advanced Dashboard),
  `/binary` (binary symbols viewer), `/clickstack` (ClickStack observability UI - "isn't meant for production
  environments").

The interfaces overview positions HTTP as "documented and easy to use directly" versus native TCP with
"less overhead"; both can be secured with TLS.

## 2. Sending queries

Three methods:

1. URL parameter: `GET /?query=SELECT%201`
2. POST body with `--data-binary @-`
3. Hybrid - begin the query in the URL parameter and complete via POST (a line feed separates the parts)

**GET requests are read-only**; data modifications require POST. Default response format is **TabSeparated**,
changeable via a `FORMAT` clause in the SQL or the `default_format` parameter.

Documented curl examples:

```
curl 'http://localhost:8123/'
curl 'http://localhost:8123/?query=SELECT%201'
curl 'http://user:password@localhost:8123/' -d @-
curl 'http://localhost:8123/?user=user&password=password' -d @-
curl -H 'X-ClickHouse-User: user' -H 'X-ClickHouse-Key: password' 'http://localhost:8123/' -d @-
echo 'SELECT 1' | curl 'http://localhost:8123/' --data-binary @-
echo 'SELECT 1' | curl 'http://localhost:8123/?query=' --data-binary @-
echo '1' | curl 'http://localhost:8123/?query=SELECT' --data-binary @-
echo 'CREATE TABLE t (a UInt8) ENGINE = Memory' | curl 'http://localhost:8123/' --data-binary @-
echo 'INSERT INTO t VALUES (1),(2),(3)' | curl 'http://localhost:8123/' --data-binary @-
```

## 3. Authentication

- HTTP Basic Auth: `curl 'http://user:password@localhost:8123/'`
- URL parameters `?user=user&password=password` (**not recommended**)
- Headers `X-ClickHouse-User` and `X-ClickHouse-Key`
- Default user is `default` with empty password.

## 4. X-ClickHouse-* headers

| Header | Content |
|---|---|
| `X-ClickHouse-Query-Id` | Unique query identifier |
| `X-ClickHouse-Summary` | JSON with query stats (rows read, bytes read, elapsed time, memory usage) |
| `X-ClickHouse-Server-Display-Name` | Server hostname/identifier |
| `X-ClickHouse-Format` | Response data format used |
| `X-ClickHouse-Timezone` | Server timezone |
| `X-ClickHouse-Exception-Code` | Error code if an exception occurred |
| `X-ClickHouse-Exception-Tag` | 16-byte random tag matching the exception block tag |
| `X-ClickHouse-Progress` | Progress metrics: read_rows, read_bytes, total_rows_to_read, written_rows, written_bytes, elapsed_ns, memory_usage |
| `X-ClickHouse-User` | Request header specifying username |
| `X-ClickHouse-Key` | Request header specifying password |
| `X-ClickHouse-Database` | Request header specifying default database |

## 5. URL parameters

| Parameter | Purpose |
|---|---|
| `query` | SQL query text via URL parameter |
| `database` | Default database for query execution |
| `default_format` | Override default TabSeparated format |
| `session_id` | Identifier for persistent session |
| `session_timeout` | Session inactivity timeout in seconds (default 60s) |
| `session_check` | Check session status (value: 1) |
| `compress` | Request server-side compression (value: 1) |
| `decompress` | Decompress client POST data (value: 1) |
| `enable_http_compression` | Enable HTTP-compressed responses |
| `http_zlib_compression_level` | Compression intensity |
| `buffer_size` | Response buffering byte threshold |
| `wait_end_of_query` | Buffer entire response before sending (value: 1) |
| `role` | Set user role(s) for query execution |
| `query_id` | Custom query identifier |
| `quota_key` | Quota key for rate limiting |
| `max_result_bytes` | Maximum result size in bytes |
| `max_block_size` | Block size for query processing |
| `profile` | Settings profile to apply |

## 6. Compression

Accepted HTTP compression methods: **gzip, br, deflate, xz, zstd, lz4, bz2, snappy**.

- Request compression: set `Content-Encoding` on the request (and `decompress=1` for client POST data
  the server should decompress).
- Response compression: set `Accept-Encoding` plus `enable_http_compression`.
- `http_zlib_compression_level` controls intensity.

## 7. Sessions, progress, buffering

- Sessions via the `session_id` GET parameter; default timeout 60 seconds, adjustable with `session_timeout`;
  check status with `session_check=1`.
- Enable `send_progress_in_http_headers` to receive JSON progress in `X-ClickHouse-Progress` headers.
- `buffer_size` and `wait_end_of_query` control buffering. `wait_end_of_query=1` buffers the entire response
  in server memory or temp files, delaying headers until completion - this prevents error text appearing
  mid-stream in a formatted output.

## 8. Roles

Since **24.4**, specify roles via `?role=my_role`, or multiple roles with repeated parameters:
`?role=role1&role=role2`.

## 9. Parameterized queries

Placeholders use `{name:Type}` syntax; values are passed as `param_<name>` fields:

```
-F 'query=select {p1:UInt8} + {p2:UInt8}' -F "param_p1=3" -F "param_p2=4"
```

## 10. Error handling - the HTTP 200 caveat

**HTTP 200 does not guarantee query success.** Responses are streamed, so errors may appear in the body after
headers were already sent. Mitigations:

- `wait_end_of_query=1` buffers the whole response so errors surface in the status/headers.
- For JSON/XML formats, set `http_write_exception_in_output_format=1` to embed the exception inside valid
  formatted output.
- Exceptions carry a random 16-byte tag matching the `X-ClickHouse-Exception-Tag` header, letting clients
  distinguish genuine exception blocks from data.
- `X-ClickHouse-Exception-Code` carries the error code when an exception occurred.

## 11. Custom HTTP handlers

Configured via `http_handlers` in `config.xml`. Handler types:

| Type | Behavior |
|---|---|
| `predefined_query_handler` | Execute fixed queries |
| `dynamic_query_handler` | Extract the query from URL parameters |
| `static` | Return fixed content or files |
| `redirect` | Issue 302 redirects |

Rule matching: `url` (regex supported with the `regex:` prefix), `method`, `headers`, and `full_url`.
The `_request_body` virtual parameter provides raw POST data to handlers. Custom response headers can be set
per handler via `http_response_headers`, or globally with `common_http_response_headers`.

## Sources

- https://clickhouse.com/docs/concepts/features/interfaces/http.md
- https://clickhouse.com/docs/concepts/features/interfaces/overview.md
