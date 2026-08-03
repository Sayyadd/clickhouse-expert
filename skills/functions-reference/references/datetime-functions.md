# Date & time functions (deep reference)

Version-source note: the live docs pages for this family are truncated by tooling; facts marked
**(v24.8 docs)**, **(v24.12 docs)** or **(v23.3 docs)** were read from pinned official ClickHouse
repo docs at those release tags. They are accurate as of that release — re-verify on your
version if behavior is critical.

Contents:
1. [Current time](#1-current-time)
2. [toStartOf* rounding family](#2-tostartof-rounding-family)
3. [toStartOfInterval](#3-tostartofinterval)
4. [Week and day-of-week modes](#4-week-and-day-of-week-modes)
5. [Component extractors](#5-component-extractors)
6. [dateDiff / age / dateTrunc / dateName](#6-datediff--age--datetrunc--datename)
7. [Arithmetic: add*/subtract*/date_add](#7-arithmetic-addsubtractdate_add)
8. [Unix timestamps and timezones](#8-unix-timestamps-and-timezones)
9. [Construction and numeric encodings](#9-construction-and-numeric-encodings)
10. [formatDateTime specifier table](#10-formatdatetime-specifier-table)
11. [formatDateTimeInJodaSyntax placeholders](#11-formatdatetimeinjodasyntax-placeholders)
12. [parseDateTime* family](#12-parsedatetime-family)
13. [Time-window functions (tumble/hop)](#13-time-window-functions-tumblehop)

## 1. Current time

```sql
now([timezone])          -- aliases current_timestamp, localtimestamp → DateTime
now64([scale[, tz]])     -- scale 0..9, default 3 (ms) → DateTime64
nowInBlock([tz])         -- evaluated per data block → DateTime
nowInBlock64([scale[, tz]])
today()                  -- aliases curdate, current_date  (v24.8 docs)
yesterday()              -- = today() - 1                  (v24.8 docs)
UTCTimestamp()           -- = now('UTC'); added v22.11 for MySQL compat
serverTimezone()         -- server timezone name → String
```

`now()` is computed once at query analysis — constant across the whole query. `nowInBlock`
differs between blocks in long-running queries. Examples: `now('Asia/Istanbul')` →
`2020-10-17 10:42:23`; `now64(9, 'Asia/Istanbul')` → `2022-08-21 22:34:26.196542766`.

## 2. toStartOf* rounding family (v24.8 docs)

| Function | Accepts | Returns |
|---|---|---|
| `toStartOfYear(v)` | Date, Date32, DateTime, DateTime64 | first day of year → Date |
| `toStartOfISOYear(v)` | same | first day of ISO year → Date |
| `toStartOfQuarter(v)` | same | first day of quarter → Date |
| `toStartOfMonth(v)` | same | first day of month → Date |
| `toLastDayOfMonth(v)` | same | last day of month → Date |
| `toMonday(v)` | same | nearest Monday on or before → Date |
| `toStartOfWeek(t[, mode[, tz]])` | same | nearest Sunday or Monday on or before, per mode → Date |
| `toLastDayOfWeek(t[, mode[, tz]])` | same | nearest Sunday or Monday on or after, per mode → Date |
| `toStartOfDay(v)` | same | start of day → DateTime |
| `toStartOfHour(v)` | DateTime, DateTime64 only | start of hour → DateTime |
| `toStartOfFifteenMinutes(v)` | DateTime, DateTime64 only | → DateTime |
| `toStartOfTenMinutes(v)` | DateTime, DateTime64 only | → DateTime |
| `toStartOfFiveMinutes(v)` | DateTime, DateTime64 only | → DateTime |

Type asymmetry: sub-hour rounders do not accept Date/Date32. Sub-second rounders
(`toStartOfSecond/Millisecond/Microsecond/Nanosecond`) and `toStartOfMinute` exist as documented
headings (details not captured in the research notes).

## 3. toStartOfInterval

```sql
toStartOfInterval(value, INTERVAL x unit[, time_zone])
toStartOfInterval(value, INTERVAL x unit[, origin[, time_zone]])   -- align to origin (v24.12 docs)
-- emulates TimescaleDB time_bucket() / PostgreSQL date_bin()
```

Generalizes the toStartOf* family: `toStartOfInterval(t, INTERVAL 1 YEAR)` ==
`toStartOfYear(t)`; `INTERVAL 15 MINUTE` == `toStartOfFifteenMinutes(t)` (v24.8 docs). Also
accepts function-built intervals: `toStartOfInterval(time, toIntervalHour(4))`,
`toStartOfInterval(ts, toIntervalMillisecond(100))`.

Fixed reference points per unit (v24.12 docs):

| Interval | Buckets aligned from |
|---|---|
| YEAR | year 0 |
| QUARTER | 1900 Q1 |
| MONTH | 1900 January |
| WEEK | 1970, 1st week |
| DAY | 1970-01-01 |
| HOUR | midnight of the day (special: only hour values 1-23 are useful) |
| MINUTE / SECOND / MILLISECOND / MICROSECOND / NANOSECOND | 1970-01-01 00:00:00 |

Origin overload (v24.12 docs):

```sql
SELECT toStartOfInterval(toDateTime('2023-01-01 14:45:00'),
  INTERVAL 1 MINUTE, toDateTime('2023-01-01 14:35:30'));   -- 2023-01-01 14:44:30
```

Time-bucket gap filling combines with `ORDER BY ... WITH FILL STEP toIntervalHour(1)`.

## 4. Week and day-of-week modes (v24.8 docs)

```sql
toWeek(t[, mode[, tz]])       -- alias WEEK
toYearWeek(t[, mode[, tz]])   -- alias YEARWEEK; year in result may differ from the date's year
                              -- for the first/last week
toISOWeek(t)                  -- equivalent to toWeek(t, 3)
toISOYear(t[, tz])            -- ISO year number → UInt16
```

`toWeek` mode table (also used by `toStartOfWeek`/`toLastDayOfWeek`):

| Mode | First day | Range | Week 1 is the first week ... |
|---|---|---|---|
| 0 | Sunday | 0-53 | with a Sunday in this year |
| 1 | Monday | 0-53 | with 4 or more days this year |
| 2 | Sunday | 1-53 | with a Sunday in this year |
| 3 | Monday | 1-53 | with 4 or more days this year |
| 4 | Sunday | 0-53 | with 4 or more days this year |
| 5 | Monday | 0-53 | with a Monday in this year |
| 6 | Sunday | 1-53 | with 4 or more days this year |
| 7 | Monday | 1-53 | with a Monday in this year |
| 8 | Sunday | 1-53 | contains January 1 |
| 9 | Monday | 1-53 | contains January 1 |

"With 4 or more days this year" modes follow ISO 8601:1988. **The default mode when omitted is
not confirmed in the docs read — pass the mode explicitly** in production SQL.

`toDayOfWeek(t[, mode[, tz]])` (alias DAYOFWEEK) mode table:

| Mode | First day | Range |
|---|---|---|
| 0 | Monday | 1-7 |
| 1 | Monday | 0-6 |
| 2 | Sunday | 0-6 |
| 3 | Sunday | 1-7 |

For Friday 2023-04-21: mode 0 → 5, mode 1 → 4.

## 5. Component extractors (v24.8 docs)

| Function | Alias(es) | Accepts | Returns |
|---|---|---|---|
| `toYear` | YEAR | Date, Date32, DateTime, DateTime64 | UInt16 |
| `toQuarter` | QUARTER | same | 1-4 UInt8 |
| `toMonth` | MONTH | same | 1-12 UInt8 |
| `toDayOfYear` | DAYOFYEAR | same | 1-366 UInt16 |
| `toDayOfMonth` | DAYOFMONTH, DAY | same | 1-31 UInt8 |
| `toHour` | HOUR | DateTime, DateTime64 | 0-23 UInt8 |
| `toMinute` | MINUTE | DateTime, DateTime64 | 0-59 UInt8 |
| `toSecond` | SECOND | DateTime, DateTime64 | 0-59 UInt8 |

`toMillisecond` exists (details not captured). `toRelativeYearNum/QuarterNum/MonthNum/WeekNum/
DayNum/HourNum/MinuteNum/SecondNum` convert to a unit count "starting from a certain fixed point
in the past" — only differences between two values are meaningful (v24.8 docs). `toTime`
converts a datetime to a fixed date preserving the time-of-day (v24.8 docs).

## 6. dateDiff / age / dateTrunc / dateName

```sql
dateDiff(unit, startdate, enddate[, tz])  -- boundaries crossed → Int64
-- aliases: timestampDiff, TIMESTAMP_DIFF, DATE_DIFF, date_diff, timestamp_diff
age('unit', startdate, enddate[, tz])     -- full elapsed units → Int32
```

Shared unit vocabulary (each row lists accepted spellings):

```
nanosecond|nanoseconds|ns        microsecond|microseconds|us|u    millisecond|milliseconds|ms
second|seconds|ss|s              minute|minutes|mi|n              hour|hours|hh|h
day|days|dd|d                    week|weeks|wk|ww                 month|months|mm|m
quarter|quarters|qq|q            year|years|yyyy|yy
```

```sql
SELECT age('hour', toDateTime('2018-01-01 22:30:00'), toDateTime('2018-01-02 23:00:00'));      -- 24
SELECT dateDiff('hour', toDateTime('2018-01-01 22:00:00'), toDateTime('2018-01-02 23:00:00')); -- 25
```

```sql
dateTrunc(unit, datetime[, tz])   -- alias DATE_TRUNC
-- units: nanosecond/microsecond/millisecond (DateTime64 only), second, minute, hour,
--        day, week, month, quarter, year; returns DateTime or DateTime64 per unit
dateName(date_part, date[, tz])   -- → String
-- parts: year, quarter, month, week, dayofyear, day, weekday, hour, minute, second
SELECT dateName('month', toDateTime('2021-04-14 11:22:33'));   -- April
monthName(datetime)
```

Component setters: `changeYear, changeMonth, changeDay, changeHour, changeMinute, changeSecond`.

## 7. Arithmetic: add*/subtract*/date_add

Full family: `addNanoseconds, addMicroseconds, addMilliseconds, addSeconds, addMinutes,
addHours, addDays, addWeeks, addMonths, addQuarters, addYears, addInterval,
addTupleOfIntervals, addDate` and the mirrored `subtract*` set plus `subDate`.

Return-type rule (live page): `addYears/addMonths/addWeeks/addDays` (and subtract*) preserve the
input type (Date stays Date); `addHours/addMinutes/addSeconds` promote Date to
DateTime/DateTime64(3).

```sql
SELECT addDays(toDate('2024-01-01'), 5);        -- 2024-01-06
SELECT subtractMonths(toDate('2024-01-01'), 1); -- 2023-12-01
```

SQL-style forms (v24.8 docs; unit is an unquoted keyword: second, minute, hour, day, week,
month, quarter, year):

```sql
date_add(unit, value, date)  |  date_add(date, INTERVAL value unit)   -- aliases dateAdd, DATE_ADD
date_sub(unit, value, date)  |  date_sub(date, INTERVAL value unit)   -- aliases dateSub, DATE_SUB
timestamp_add(date, INTERVAL value unit)                              -- alias TIMESTAMP_ADD
timestamp_sub(unit, value, date)                                      -- alias TIMESTAMP_SUB
addDate(date, interval)  |  subDate(date, interval)                   -- ADDDATE / SUBDATE

SELECT date_add(YEAR, 3, toDate('2018-01-01'));                     -- 2021-01-01
SELECT timestamp_add(toDate('2018-01-01'), INTERVAL 3 MONTH);       -- 2018-04-01
SELECT timestamp_sub(MONTH, 5, toDateTime('2018-12-18 01:02:03'));  -- 2018-07-18 01:02:03
SELECT addDate(toDate('2018-01-01'), INTERVAL 3 YEAR);              -- 2021-01-01
```

`addInterval(i1, i2)` returns a tuple of intervals; `addTupleOfIntervals(dt, intervals)`
applies several at once. Operator form: `now() + INTERVAL 4 DAY + INTERVAL 3 HOUR`.

## 8. Unix timestamps and timezones

```sql
toUnixTimestamp(date)  |  toUnixTimestamp(str[, tz])   -- → UInt32   (v24.8 docs)
fromUnixTimestamp(ts)                                  -- → DateTime
fromUnixTimestamp(ts, format[, tz])                    -- → String; alias FROM_UNIXTIME
fromUnixTimestampInJodaSyntax(ts[, format[, tz]])
SELECT fromUnixTimestamp(1234334543, '%Y-%m-%d %R:%S');                          -- 2009-02-11 14:42:23
SELECT fromUnixTimestampInJodaSyntax(1234334543, 'yyyy-MM-dd HH:mm:ss', 'UTC');  -- 2009-02-11 06:42:23
```

Sub-second (v23.3 docs wording):

```sql
toUnixTimestamp64Milli|Micro|Nano(dt64)    -- DateTime64 → Int64; output is a UTC timestamp,
                                           -- NOT in the DateTime64's timezone
fromUnixTimestamp64Milli|Micro|Nano(i64[, tz])  -- input treated as UTC
-- fromUnixTimestamp64Second also listed on the live page
```

Timezone handling (v24.8 docs):

```sql
toTimezone(value, tz)   -- changes only the timezone attribute/rendering;
                        -- the internal Unix-seconds value is unchanged → DateTime
timeZoneOf(value)       -- alias timezoneOf; timezone name of a DateTime/DateTime64 → String
timeZoneOffset(value)   -- alias timezoneOffset; offset from UTC in seconds, DST- and
                        -- history-aware → Int32
fromUTCTimestamp(...)   -- listed on the live page
```

Operator forms: `expr AT TIME ZONE 'UTC'` → `toTimeZone(expr, 'UTC')`. Most date functions
accept a trailing optional timezone argument; omitted = server/session timezone.

`timeSlot(time[, tz])` rounds down to the half-hour (v24.8 docs):
`timeSlot(toDateTime('2000-01-02 03:04:05','UTC'))` → `2000-01-02 03:00:00`.
(The plural `timeSlots(...)` function was not verified in the docs read — confirm before use.)

## 9. Construction and numeric encodings

```sql
makeDate(year, month, day)                       -- 2023-02-28
makeDate32(...), makeDateTime(y,m,d,h,mi,s[,tz]), makeDateTime64(...)
toYYYYMM(d)          -- UInt32 = YYYY*100 + MM                        (v24.8 docs)
toYYYYMMDD(d)        -- UInt32 = YYYY*10000 + MM*100 + DD             (v24.8 docs)
toYYYYMMDDhhmmss(d)  -- UInt64                                        (v24.8 docs)
YYYYMMDDToDate, YYYYMMDDToDate32, YYYYMMDDhhmmssToDateTime, YYYYMMDDhhmmssToDateTime64
toDaysSinceYearZero(date)   -- days since 0000-01-01 (proleptic Gregorian, ISO 8601):
                            -- toDaysSinceYearZero(toDate('2023-09-08')) → 713569  (v24.8 docs)
fromDaysSinceYearZero, fromDaysSinceYearZero32, fromModifiedJulianDay[OrNull]
```

## 10. formatDateTime specifier table

```sql
formatDateTime(datetime, format[, timezone])   -- MySQL-style
```

| Spec | Meaning | Example | | Spec | Meaning | Example |
|---|---|---|---|---|---|---|
| `%a` | abbrev weekday | Mon | | `%M` | full month name | January |
| `%b` | abbrev month | Jan | | `%n` | newline | |
| `%c` | month 01-12 | 01 | | `%p` | AM/PM | PM |
| `%C` | year/100 | 20 | | `%Q` | quarter 1-4 | 1 |
| `%d` | day zero-padded | 02 | | `%r` | 12h HH:MM AM/PM | 10:30 PM |
| `%D` | %m/%d/%y | 01/02/18 | | `%R` | 24h HH:MM | 22:33 |
| `%e` | day space-padded | 2 | | `%s` | second | 44 |
| `%f` | fractional second | 123456 | | `%S` | second | 44 |
| `%F` | %Y-%m-%d | 2018-01-02 | | `%t` | tab | |
| `%g` | 2-digit ISO year | 18 | | `%T` | %H:%i:%S | 22:33:44 |
| `%G` | 4-digit ISO-week year | 2018 | | `%u` | ISO weekday Mon=1 | 2 |
| `%h` | hour 12h | 09 | | `%V` | ISO week 01-53 | 01 |
| `%H` | hour 24h | 22 | | `%w` | weekday Sun=0 | 2 |
| `%i` | minute | 33 | | `%W` | full weekday name | Monday |
| `%I` | hour 12h | 10 | | `%y` | 2-digit year | 18 |
| `%j` | day of year | 002 | | `%Y` | year | 2018 |
| `%k` | hour 24h | 14 | | `%z` | UTC offset +-HHMM | -0500 |
| `%l` | hour 12h | 09 | | `%%` | literal % | % |
| `%m` | month 01-12 | 01 | | | | |

Version behavior notes (from the docs): before v23.4, `%f` printed a single `0` for types
without fractional seconds, and `%M` printed minutes instead of the month name; before v25.1,
`%f` printed as many digits as the DateTime64 scale instead of fixed 6.

**Gotcha:** `%M` = month name; minutes are `%i` — opposite of strftime intuition.

## 11. formatDateTimeInJodaSyntax placeholders

```sql
formatDateTimeInJodaSyntax(datetime, format[, timezone])
```

| Ph | Meaning | Example | | Ph | Meaning | Example |
|---|---|---|---|---|---|---|
| G | era | AD | | K | hour of halfday 0-11 | 0 |
| C | century of era | 20 | | h | clockhour of halfday 1-12 | 12 |
| Y | year of era | 1996 | | H | hour of day 0-23 | 0 |
| x | weekyear (not supported yet) | 1996 | | k | clockhour of day 1-24 | 24 |
| w | week of weekyear (not supported yet) | 27 | | m | minute | 30 |
| e | day of week (number) | 2 | | s | second | 55 |
| E | day of week (text) | Tuesday; Tue | | S | fraction of second | 978 |
| y | year | 1996 | | z | time zone (text) | EST |
| D | day of year | 189 | | Z | time zone offset | -0800 |
| M | month | July; Jul; 07 | | ' | text escape | |
| d | day of month | 10 | | '' | literal single quote | ' |
| a | halfday | PM | | | | |

## 12. parseDateTime* family

These live on the **type-conversion** functions page, not the date-time page.

```sql
parseDateTime(str, format[, tz])            -- MySQL format; throws on mismatch → DateTime
parseDateTimeOrNull / parseDateTimeOrZero   -- NULL / 1970-01-01 00:00:00 on failure
parseDateTime64(...), parseDateTime64OrNull/OrZero
parseDateTimeInJodaSyntax[OrNull|OrZero], parseDateTime64InJodaSyntax[OrNull|OrZero]
parseDateTimeBestEffort(str[, tz])          -- heuristic: ISO 8601, RFC 1123, Unix timestamps,
                                            -- various separators, syslog format
parseDateTimeBestEffortOrNull / OrZero
parseDateTimeBestEffortUS[OrNull|OrZero]    -- ambiguous 02/10/2025 read as month/day
parseDateTime32BestEffort[OrNull|OrZero]
parseDateTime64BestEffort(str[, precision[, tz]])   -- precision 3 = ms, 6 = us
parseDateTime64BestEffortUS[OrNull|OrZero]

SELECT parseDateTime('2025-01-04+23:00:00', '%Y-%m-%d+%H:%i:%s');   -- 2025-01-04 23:00:00
SELECT parseDateTimeBestEffort('23/10/2025 12:12:57');              -- 2025-10-23 12:12:57
SELECT parseDateTime64BestEffort('2025-01-01 01:01:00.123', 3);
```

## 13. Time-window functions (tumble/hop)

```sql
tumble(time_attr, interval[, tz])       -- ('2024-07-04 00:00:00','2024-07-05 00:00:00')
tumbleStart(...)                        -- inclusive lower bound
tumbleEnd(...)                          -- exclusive upper bound
hop(time_attr, hop_interval, window_interval[, tz])   -- overlapping windows
hopStart(...), hopEnd(...), windowID(...)

SELECT tumble(now(), toIntervalDay('1'));
SELECT hop(now(), INTERVAL '1' DAY, INTERVAL '2' DAY);
```

Sources: https://clickhouse.com/docs/sql-reference/functions/date-time-functions,
https://clickhouse.com/docs/sql-reference/functions/type-conversion-functions,
https://clickhouse.com/docs/sql-reference/functions/time-window-functions,
https://clickhouse.com/docs/use-cases/time-series/basic-operations, plus pinned repo docs
(v24.8.4.13-lts, v24.12.6.70-stable, v23.3.22.3-lts) for live-page truncated tails.
