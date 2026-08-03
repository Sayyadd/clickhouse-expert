# Formats reference — catalog, settings, type maps, schema inference

Contents:
1. Format catalog (input/output support)
2. CSV and TSV (rules + settings)
3. JSON family (JSONEachRow and friends)
4. Parquet (type maps + settings)
5. Native and RowBinary
6. Avro and AvroConfluent
7. Protobuf / CapnProto / other special formats
8. Values, SQLInsert, MySQLDump, LineAsString, Template, Regexp
9. General format settings
10. Schema inference

## 1. Format catalog (selected; ✔ input / output)

Full both-ways: TabSeparated (+Raw/WithNames/WithNamesAndTypes), CSV (+WithNames/WithNamesAndTypes), CustomSeparated family, Values, JSON, JSONColumns, JSONCompact, JSONEachRow (aliases JSONLines/NDJSON/JSONL), JSONStringsEachRow, JSONCompactEachRow (+WithNames/WithNamesAndTypes), JSONCompactStringsEachRow variants, JSONObjectEachRow, BSONEachRow, TSKV, Protobuf/ProtobufSingle/ProtobufList, Avro, AvroConfluent, Parquet, Arrow/ArrowStream, ORC, Npy, RowBinary (+WithNames/WithNamesAndTypes), Native, CapnProto, LineAsString, RawBLOB, MsgPack, GeoJSON.

Input-only: TemplateIgnoreSpaces, HiveText, JSONAsString, JSONAsObject, ParquetMetadata, One, RowBinaryWithDefaults, RowBinaryWithNamesAndTypesAndDefaults, Regexp, MySQLDump, DWARF, Form.

Output-only: SQLInsert, Vertical, JSONStrings, PrettyJSONEachRow, *WithProgress variants, all Pretty* variants, Prometheus, Null, Hash, XML, Markdown, MySQLWire, PostgreSQLWire, ODBCDriver2, LineAsStringWithNames(AndTypes).

## 2. CSV and TSV

CSV per RFC 4180: rows quoted with double quotes (embedded `"` doubled); LF row separator (LF/CRLF/CR accepted on parse); both quote styles accepted on input; NULL is `\N`; arrays serialize via TabSeparated-then-quote; tuples flatten to separate columns (nesting lost).

CSV settings (name -> default):

| Setting | Default |
|---|---|
| `format_csv_delimiter` | `,` |
| `format_csv_allow_single_quotes` | `true` |
| `format_csv_allow_double_quotes` | `true` |
| `format_csv_null_representation` | `\N` |
| `input_format_csv_empty_as_default` | `true` |
| `input_format_csv_missing_nullable_as_empty_string` | `false` |
| `input_format_csv_enum_as_number` | `false` |
| `input_format_csv_use_best_effort_in_schema_inference` | `true` |
| `input_format_csv_arrays_as_nested_csv` | `false` |
| `output_format_csv_crlf_end_of_line` | `false` |
| `input_format_csv_skip_first_lines` | `0` |
| `input_format_csv_detect_header` | `true` |
| `input_format_csv_skip_trailing_empty_lines` | `false` |
| `input_format_csv_trim_whitespaces` | `true` |
| `input_format_csv_allow_whitespace_or_tab_as_delimiter` | `false` |
| `input_format_csv_allow_variable_number_of_columns` | `false` |
| `input_format_csv_use_default_on_bad_values` | `false` |
| `input_format_csv_try_infer_numbers_from_strings` | `false` |

TSV: tab-separated values, LF-terminated rows; output escapes `\b \f \r \n \t \0 \' \\` (parse additionally accepts `\a \v \xHH \c`); NULL `\N` via `format_tsv_null_representation`; empty string parses as integer zero; dates `YYYY-MM-DD`, timestamps `YYYY-MM-DD hh:mm:ss` or 10-digit Unix; ENUMs by name or id (`input_format_tsv_enum_as_number` prioritizes ids). `TabSeparatedRaw` handles unescaped tabs/line breaks.

TSV settings: `input_format_tsv_empty_as_default` = `false` (NOTE: asymmetric with CSV's `true`), `input_format_tsv_detect_header` = `true`, `input_format_tsv_skip_first_lines` = `0`, `input_format_tsv_use_best_effort_in_schema_inference` = `true`, `output_format_tsv_crlf_end_of_line` = `false`, `input_format_tsv_crlf_end_of_line` = `false`, `input_format_tsv_skip_trailing_empty_lines` = `false`, `input_format_tsv_allow_variable_number_of_columns` = `false`.

Import/export methods: pipe (`clickhouse-client -q "INSERT INTO t FORMAT CSV" < file.csv`), `FROM INFILE` (auto format detection), `file()`/`url()`/`s3()`, `INTO OUTFILE 'data.csv.gz' COMPRESSION 'gzip'`.

## 3. JSON family

**JSONEachRow** (JSONLines/NDJSON/JSONL): one complete JSON object per line; unknown fields skipped when `input_format_skip_unknown_fields = 1`.

```sql
INSERT INTO football FROM INFILE 'football.json' FORMAT JSONEachRow;
SELECT * FROM football FORMAT JSONEachRow;
```

S3 bulk JSON load with auto-detection of format and compression:

```sql
INSERT INTO pypi SELECT * FROM s3(
  'https://datasets-documentation.s3.eu-west-3.amazonaws.com/pypi/json/*.json.gz');
```

Semi-structured data: `SET enable_json_type = 1` and use a `JSON` column, but the docs advise "Prefer static schemas where possible" — consider Tuple/Array/Nested/Dynamic/Variant for predictable nesting.

Other members:
- **JSONAsObject** — each JSON line stored as one object in a `JSON` column (no per-key parsing); for dynamically-keyed JSON and irreconcilable column types.
- **JSONAsString** — raw JSON preserved in a String column; "can only be parsed for a table with a single field of type String" (other columns must be DEFAULT/MATERIALIZED or omitted); comma-separated objects or a bracketed array become separate rows.
- **JSONObjectEachRow** — objects as properties; `format_json_object_each_row_column_for_object_name` captures the parent key.
- **JSONCompactEachRow** — positional arrays. **JSONColumns / JSONCompactColumns** — column-oriented. **BSONEachRow** — MongoDB compatibility.
- Nested dot-notation extraction: `input_format_import_nested_json = 1`.

`JSON` output format structure: `meta`, `data`, `rows`, `rows_before_limit_at_least`, `statistics`, plus `totals`/`extremes` when applicable. Settings: `output_format_json_quote_64bit_integers` (enabled), `output_format_json_quote_denormals` (NaN/Inf), `input_format_json_validate_types_from_metadata`.

## 4. Parquet

Reading (Parquet -> ClickHouse): BOOLEAN->Bool; U/INT_8/16/32/64 -> matching U/Int; DATE->Date32; TIMESTAMP,TIME->DateTime64; FLOAT/DOUBLE->Float32/64; INT96->DateTime64(9,'UTC'); BYTE_ARRAY/UTF8/ENUM/BSON->String; JSON->JSON; FIXED_LEN_BYTE_ARRAY->FixedString; DECIMAL->Decimal; LIST->Array; MAP->Map; struct->Tuple; FLOAT16->Float32; UUID->FixedString(16); INTERVAL->FixedString(12); GeoParquet -> geo types.

Writing (ClickHouse -> Parquet) notable: IPv4->UINT_32; IPv6->FIXED_LEN_BYTE_ARRAY(16); Date(16-bit)->DATE(32-bit); DateTime(32-bit)->TIMESTAMP(64-bit ms); Int128/256 family->FIXED_LEN_BYTE_ARRAY little-endian; Geo->BYTE_ARRAY (WKB) + GeoParquet metadata.

```sql
INSERT INTO football FROM INFILE 'football.parquet' FORMAT Parquet;
SELECT * FROM football INTO OUTFILE 'football.parquet' FORMAT Parquet;
```

Input settings (default): `input_format_parquet_filter_push_down` (1), `input_format_parquet_bloom_filter_push_down` (0), `input_format_parquet_allow_missing_columns` (1), `input_format_parquet_case_insensitive_column_matching` (0), `input_format_parquet_preserve_order` (0), `input_format_parquet_max_block_size` (65409), `input_format_parquet_prefer_block_bytes` (16744704), `input_format_parquet_enable_row_group_prefetch` (1), `input_format_parquet_enable_json_parsing` (1), `input_format_parquet_allow_geoparquet_parser` (1), `input_format_parquet_local_file_min_bytes_for_seek` (8192), `input_format_parquet_local_time_as_utc` (true).

Output settings (default): `output_format_parquet_compression_method` (`zstd`; options snappy/lz4/brotli/zstd/gzip/none), `output_format_parquet_row_group_size` (1000000), `output_format_parquet_row_group_size_bytes` (536870912), `output_format_parquet_string_as_string` (1), `output_format_parquet_fixed_string_as_fixed_byte_array` (1), `output_format_parquet_parallel_encoding` (1), `output_format_parquet_data_page_size` (1048576), `output_format_parquet_batch_size` (1024), `output_format_parquet_write_page_index` (1), `output_format_parquet_geometadata` (1).

Gotcha: `.parquet.snappy` files need explicit `compression_method='none'` in s3() or ClickHouse tries to decompress the whole file.

## 5. Native and RowBinary

**Native** — "truly columnar in that it does not convert columns to rows"; blocks contain row count, column count, names, types, then column data. Used by server-to-server, CLI, C++ clients. Best for ClickHouse-only dumps and high-performance transfer; not for manual editing or cross-platform exchange.

```sql
SELECT * FROM some_data INTO OUTFILE 'data.clickhouse' COMPRESSION 'lz4' FORMAT Native;
INSERT INTO sometable FROM INFILE 'data.clickhouse' FORMAT Native;
```

```bash
curl -XPOST "http://localhost:8123?default_format=Native" \
  --data-binary "SELECT number, toString(number) AS str FROM system.numbers LIMIT 3" > out.bin
```

**RowBinary** — consecutive rows/values without separators; "less efficient than the Native format since it is row-based". After `FORMAT RowBinary`: optional whitespace, exactly one newline, then binary data. Encoding highlights: LEB128 lengths; little-endian integers/floats; Bool 1 byte; String = LEB128 len + bytes; FixedString(N) zero-padded; Date UInt16 days, DateTime UInt32 seconds, DateTime64 Int64 ticks; UUID two little-endian UInt64 with byte-reversed halves; IPv4 UInt32 little-endian (NOT network order); IPv6 16 bytes big-endian; Nullable = flag byte + value; Array = LEB128 count + elements; Variant = alphabetical type-index byte (`0xFF` null).

Variants: `RowBinaryWithNames`, `RowBinaryWithNamesAndTypes`, `RowBinaryWithDefaults`, `RowBinaryWithNamesAndTypesAndDefaults`. Settings: `format_binary_max_string_size` (1GiB), `output_format_binary_encode_types_in_binary_format` / `input_format_binary_decode_types_in_binary_format` (false), `output_format_binary_write_json_as_string` / `input_format_binary_read_json_as_string` (false).

```sql
SELECT * FROM file('data.binary', RowBinary, 'path String, month Date, hits UInt32') LIMIT 5;
```

## 6. Avro and AvroConfluent

Avro: root schema must be a `record`; on write, column names must match `[A-Za-z_][A-Za-z0-9_]*`. Type highlights: boolean/int/long/float/double -> ints/floats; bytes/string/fixed/enum -> String; arrays/maps/records supported; UUID/Decimal/Date/DateTime64 via logical types; fixed(16) covers IPv6 and Int128/UInt128; fixed(32) Int256/UInt256. Use explicit casts (e.g. `toDate()`) for numeric->date on load.

```sql
INSERT INTO sometable FROM INFILE 'data.avro' FORMAT Avro;
SELECT path, hits FROM file('data.avro', Avro) ORDER BY hits DESC LIMIT 5;
```

Settings: `input_format_avro_allow_missing_fields` (0), `input_format_avro_null_as_default` (0), `output_format_avro_codec` (null/deflate/snappy/zstd), `output_format_avro_sync_interval` (16384), `output_format_avro_string_column_pattern` (regex for String-as-avro-string), `output_format_avro_rows_in_file` (1).

AvroConfluent (schema registry): wire format = magic byte `0x00` + 4-byte big-endian schema ID + Avro binary datum. ClickHouse resolves schema IDs from the registry on read and registers derived schemas on write (cached). Settings: `format_avro_schema_registry_url` (URL-encoded basic-auth credentials allowed in the URL), `output_format_avro_confluent_subject`. Pairs with Kafka: `kafka_format = 'AvroConfluent'`. Debugging: `system.kafka_consumers`; kafkacat + clickhouse-local.

## 7. Protobuf / CapnProto / other special formats

Protobuf: proto2 + proto3; external schema required (cached between queries); field matching case-insensitive with `_` == `.`; nested `x.y.z` resolved; schema defaults ignored (table defaults used); `oneof` presence tracking via `input_format_protobuf_oneof_presence`; length-delimited messages (`ProtobufSingle` = no delimiter). Schema sources: `format_schema` file (default), `format_schema_source='string'` inline, `format_schema_source='query'` from a table; or `format_protobuf_use_autogenerated_schema=1`. Reload cache: `SYSTEM DROP FORMAT SCHEMA CACHE FOR Protobuf`.

```sql
SELECT * FROM some_data INTO OUTFILE 'proto.bin' FORMAT Protobuf
SETTINGS format_schema = 'schema:MessageType';
```

CapnProto: needs a `.capnp` schema (`format_schema = 'schema:PathStats'`); cast columns to match schema types.

RawBLOB: single-column tables only; export needs `LIMIT 1` to prevent file corruption.

```bash
cat image.jpg | clickhouse-client -q "INSERT INTO images FORMAT RawBLOB"
```

## 8. Values, SQLInsert, MySQLDump, LineAsString, Template, Regexp

Values: bracketed rows, commas between; `input_format_values_interpret_expressions` (true) lets the SQL parser evaluate expressions:

```sql
INSERT INTO prices FORMAT Values ('apple', 3 * 4), ('pear', length('hello') + 10);
```

SQLInsert (output): produces `INSERT INTO ... VALUES(...)` dumps — `output_format_sql_insert_table_name`, `output_format_sql_insert_include_column_names` (on), `output_format_sql_insert_max_batch_size` (65k).

MySQLDump (input): reads MySQL dumps; processes the FIRST table found; skips unknown columns and DDL.

```sql
INSERT INTO some_data FROM INFILE 'mysql.sql' FORMAT MySQLDump;
```

LineAsString: each line -> single String value; single-String-column tables only.

Template: placeholder syntax `${name:escaping}` with escaping rules CSV/JSON/Escaped/Quoted/Raw; `format_template_row` (row template file), `format_template_resultset` (layout with `${data}`); `TemplateIgnoreSpaces` tolerates whitespace between delimiters.

```sql
INSERT INTO error_log FROM INFILE 'error.log'
SETTINGS format_template_row = 'row.template' FORMAT Template;
```

Regexp (input): `format_regexp` re2 pattern with one subpattern per column; `format_regexp_escaping_rule` in CSV/JSON/Escaped/Quoted/Raw; `format_regexp_skip_unmatched` (0 throws, 1 skips).

```sql
INSERT INTO error_log FROM INFILE 'error.log'
SETTINGS format_regexp = '(.+?) \\[error\\]  client: (.+), server: (.+?)' FORMAT Regexp;
```

## 9. General format settings (name -> default)

| Setting | Default | Purpose |
|---|---|---|
| `input_format_skip_unknown_fields` | `1` | Ignore unrecognized input fields |
| `input_format_defaults_for_omitted_fields` | `1` | Defaults for missing fields |
| `input_format_null_as_default` | `1` | NULL -> column default on input |
| `input_format_allow_errors_num` | `0` | Tolerate N parse errors |
| `input_format_allow_errors_ratio` | `0` | Tolerate error ratio |
| `input_format_parallel_parsing` | `1` | Parallel input parsing |
| `output_format_parallel_formatting` | `1` | Parallel output formatting |
| `input_format_import_nested_json` | `0` | Nested JSON import |
| `date_time_input_format` | `best_effort` | Timestamp parsing strategy |
| `date_time_output_format` | `simple` | Timestamp output |

## 10. Schema inference

Works with `file()`, `s3()`, `url()`, `hdfs()`, `azureBlobStorage()` when `structure` is omitted; preview with `DESCRIBE file('hobbies.jsonl')` (add `SETTINGS describe_compact_output = 1`).

- Sampling limits: `input_format_max_rows_to_read_for_schema_inference` (25,000 rows), `input_format_max_bytes_to_read_for_schema_inference` (32MB). Data after the sample with additional columns "will be ignored and can't be queried".
- `schema_inference_make_columns_nullable`: `0` never Nullable; `1` all Nullable; `2`/`'auto'` Nullable only if NULL seen; `3` (documented current default) text formats Nullable, strongly-typed formats use file metadata.
- Type toggles (all enabled by default): `input_format_try_infer_integers`, `input_format_try_infer_dates`, `input_format_try_infer_datetimes`; plus `input_format_json_try_infer_named_tuples_from_objects`, `input_format_json_read_numbers_as_strings`.
- `schema_inference_hints = 'col1 Type1, col2 Type2'` overrides inferred types; `column_names_for_schema_inference` replaces the default `c1,c2,...` names.
- Cache: 4,096 schemas per source (`schema_inference_cache_max_elements_for_{file,s3,hdfs,url,azure}`); keyed on source+format+settings+mtime; inspect `system.schema_inference_cache`; reset with `SYSTEM CLEAR SCHEMA CACHE [FOR Source]`.
- `use_structure_from_insertion_table_in_table_functions`: `0` infer from data, `1` use insertion table, `2` (default) auto.
- For messy data combine `input_format_allow_errors_num` / `_ratio` with `schema_inference_hints`.

Sources: https://clickhouse.com/docs/interfaces/formats , https://clickhouse.com/docs/interfaces/formats/CSV , https://clickhouse.com/docs/interfaces/formats/TabSeparated , https://clickhouse.com/docs/interfaces/formats/JSONEachRow , https://clickhouse.com/docs/interfaces/formats/Parquet , https://clickhouse.com/docs/interfaces/formats/Native , https://clickhouse.com/docs/interfaces/formats/RowBinary , https://clickhouse.com/docs/interfaces/formats/Avro , https://clickhouse.com/docs/interfaces/formats/AvroConfluent , https://clickhouse.com/docs/interfaces/formats/Protobuf , https://clickhouse.com/docs/operations/settings/formats , https://clickhouse.com/docs/interfaces/schema-inference , https://clickhouse.com/docs/guides/clickhouse/data-formats/json/loading
