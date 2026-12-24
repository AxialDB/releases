# SQL in AxialDB

AxialDB has one engine and one SQL: the engine's, which is Apache DataFusion's (version 55). Every read of an AxialDB table runs in the engine, whichever way it came in. What differs between the ways in is only the spelling you may write: the `axialdb` command line takes the engine's SQL as it is, and the MySQL shim, the Postgres extension and the ODBC and JDBC drivers put their own spelling of a function into the engine's before the engine runs it. A translation changes a name, an argument order, a format, never the answer: the answer is the engine's, with the meanings of [Answers follow the engine](reads.md#answers-follow-the-engine).

| Way in | You write | What is translated |
| --- | --- | --- |
| `axialdb query`, the SDKs | The engine's SQL | Nothing |
| JDBC driver (DBeaver, Java) | The engine's SQL, with JDBC's escapes where you want them | Only what is inside an escape: `{fn ...}`, `{d ...}`, `{ts ...}` |
| ODBC driver (Tableau "Other Databases (ODBC)", Power BI, Excel) | ODBC's SQL: standard SQL, ODBC's escapes and scalar functions | The escapes, ODBC's scalar functions, and MySQL's names of them |
| MySQL shim (`mysql`, MySQL connectors, Tableau's MySQL connector) | MySQL's dialect | MySQL's functions, casts and operators the engine spells otherwise |
| Postgres extension (`psql`, Postgres drivers) | Postgres's dialect | A short list of names; the plan already holds the rest in the engine's form |

What a read may contain, and what is refused on every way in, is [what runs where](reads.md). This page is the language.

**The shims do not support the whole of MySQL's or Postgres's SQL.** AxialDB supports one dialect, the engine's. The MySQL shim and the Postgres extension let you write it from `mysql`, `psql` and your BI tool, and they translate the host's functions that reports and BI tools use, listed in [section 2](#2-what-each-way-in-translates). A form of the host's that is neither in the engine's SQL nor in that list is not supported: most are refused with the reason, and where the engine has the same spelling with another meaning, the engine's meaning holds. The ones we know are in [Answers follow the engine](reads.md#answers-follow-the-engine). Before you move a report from a host's table to an AxialDB table, run its statements on both and compare. This is about reads: the `SELECT` that creates a snapshot table is run by the host itself, in its full dialect.

## 1. The engine's SQL

This is the SQL of `axialdb query` and the SDKs, and of JDBC outside its escapes. Every form below was run on the engine on 2026-11-06. DataFusion's own reference is [datafusion.apache.org/user-guide/sql](https://datafusion.apache.org/user-guide/sql/index.html); it describes DataFusion's development branch, so a function added after version 55 is in it and not here.

### Names and literals

- `schema.table` names a table; a default schema makes the bare name work (`jdbc:axialdb://host:9742/sales`). One statement may read tables of several schemas.
- Names are folded to lower case unless double-quoted: `"Col"` keeps its case. Double quotes are always a name, single quotes always a string.
- Literals: `'text'`, `42`, `4.2` (a `DOUBLE`), `true`, `NULL`, `DATE '2024-06-01'`, `TIMESTAMP '2024-06-01 10:00:00'`, `INTERVAL '1 month'`, `INTERVAL '7 days'`.

### Statements

`SELECT` with everything DataFusion plans: `WHERE`, `GROUP BY`, `HAVING`, `ROLLUP`, `DISTINCT`, `ORDER BY`, `LIMIT` and `OFFSET`, aggregates with `FILTER (WHERE ...)` and their own `ORDER BY`, windows with frames, `WITH` (also recursive), subqueries in `FROM`, `EXISTS`, `IN (SELECT ...)`, scalar subqueries, `UNION [ALL]`, `INTERSECT`, `EXCEPT`, and joins of AxialDB tables. Nothing else: AxialDB tables are read-only, and are made with `axialdb create-tables` or a host's create.

### Types and casts

`BIGINT`, `INT`, `SMALLINT`, `DOUBLE`, `REAL`, `FLOAT`, `DECIMAL(p, s)`, `VARCHAR` and `TEXT`, `BOOLEAN`, `DATE`, `TIMESTAMP`. `CAST(x AS type)`, `x::type`, and `TRY_CAST(x AS type)`, which is NULL where the cast fails. A cast to a whole number cuts the fraction: `CAST(1.7 AS BIGINT)` is 1. A number written with a decimal point is a `DOUBLE`, so rounding it works on its nearest binary value: `CAST(1.255 AS DECIMAL(10,2))` is 1.25 and `round(1.005, 2)` is 1.00. From a text or a `DECIMAL` column the digits are exact: `CAST('1.255' AS DECIMAL(10,2))` is 1.26. `arrow_typeof(x)` names the type the engine gave an expression.

### Meanings to know

These are the engine's, on every way in, translated or not (the full table with MySQL's and Postgres's is in [Answers follow the engine](reads.md#answers-follow-the-engine)):

- **Text compares and sorts by its bytes**: `'SHIPPED'` does not equal `'shipped'`, and `Banana` sorts before `apple`. `lower(s) = 'shipped'` or `s ILIKE 'shipped'` ignore case.
- **Whole numbers divide to a whole number**: `7 / 2` is 3, `7.0 / 2` is 3.5.
- **NULL sorts last** when ascending.
- **The clock is UTC**: `now()`, `current_date`, `current_time()`. A read through a host's session also has `session_now()` and `session_date()`, the clock in that session's zone ([reads.md](reads.md), time zones).
- **`to_char` takes `strftime` specifiers**: `to_char(d, '%Y-%m-%d')`, not `'YYYY-MM-DD'`.
- **Decimal results** are within 1e-9 of exact.

### Functions

| Area | The engine has |
| --- | --- |
| Text | `upper`, `lower`, `initcap`, `length` and `char_length` (characters), `octet_length`, `bit_length`, `concat` (skips NULLs), `concat_ws`, `\|\|`, `substr`, `substring(s FROM p FOR n)`, `left`, `right`, `lpad`, `rpad`, `trim` (also `BOTH 'x' FROM`), `ltrim`, `rtrim`, `btrim`, `replace`, `translate`, `overlay(s PLACING r FROM p FOR n)`, `repeat`, `reverse`, `strpos`, `position(a IN s)`, `instr`, `find_in_set`, `split_part`, `substr_index`, `starts_with`, `ends_with`, `contains`, `ascii`, `chr`, `to_hex`, `levenshtein`, `uuid()` |
| Patterns | `LIKE`, `ILIKE`, `~`, `~*`, `SIMILAR TO` (a regular expression, as `~`: `'abc' SIMILAR TO 'b'` is true, and `%` is no wildcard), `regexp_like`, `regexp_match`, `regexp_replace(s, p, r [, 'g'])` (the first match; every one with `'g'`), `regexp_count`, `regexp_instr` |
| Numbers | `abs`, `ceil`, `floor`, `round(x [, places])` (places may be negative), `trunc(x [, places])`, `signum`, `sqrt`, `cbrt`, `power`, `exp`, `ln`, `log(x)` (**base 10**), `log(b, x)`, `log2`, `log10`, `pi()`, `random()`, `sin`, `cos`, `tan`, `asin`, `acos`, `atan`, `atan2`, `cot`, `degrees`, `radians`, `gcd`, `lcm`, `factorial`, `x % y`, `isnan`, `iszero`, `nanvl` |
| Dates and times | `now()`, `current_date`, `current_time()`, `date_part('unit', d)` and `extract(unit FROM d)` (`year`, `quarter`, `month`, `week` (ISO), `day`, `doy`, `dow` (Sunday is 0), `hour`, `minute`, `second`, `epoch`), `date_trunc('unit', d)` (a week starts on Monday), `date_bin(interval, ts)`, `to_char(d, '%...')`, `date_format` (the same), `to_timestamp(s [, '%...'])`, `to_date(s [, '%...'])`, `to_timestamp_seconds`, `to_timestamp_millis`, `to_unixtime`, `from_unixtime`, `make_date(y, m, d)`, `d + INTERVAL '1 month'`, `d - INTERVAL '7 days'`, `date - date` (days), `timestamp - timestamp` (an interval), `AT TIME ZONE`. `to_timestamp` with a format that has an hour and no minutes gives midnight: `to_timestamp('01/06/2024 10', '%d/%m/%Y %H')` is June 1, 00:00. Write the minutes: `to_timestamp(s \|\| ':00', '%d/%m/%Y %H:%M')`. An interval is added to a date or a timestamp, never to a text: `DATE '2024-01-31' + INTERVAL '1 month'`, or `CAST(s AS DATE) + ...` |
| Conditions | `CASE`, `coalesce`, `nullif`, `nvl`, `nvl2`, `ifnull`, `greatest`, `least`, `IS [NOT] DISTINCT FROM`, `BETWEEN`, `IN` |
| Aggregates | `count`, `count(DISTINCT ...)`, `sum`, `avg`, `min`, `max`, `stddev` and `stddev_samp`, `stddev_pop`, `var_samp`, `var_pop`, `corr`, `covar_samp`, `covar_pop`, `regr_*`, `median`, `approx_median`, `approx_distinct`, `approx_percentile_cont`, `percentile_cont(f) WITHIN GROUP (ORDER BY x)`, `array_agg`, `string_agg(e, sep [ORDER BY ...])`, `bool_and`, `bool_or`, `bit_and`, `bit_or`, `bit_xor`, `first_value(e ORDER BY ...)`, `last_value`, `nth_value`, `any_value`, `grouping`; each with `FILTER (WHERE ...)` |
| Windows | `row_number`, `rank`, `dense_rank`, `percent_rank`, `cume_dist`, `ntile`, `lag`, `lead`, `first_value`, `last_value`, `nth_value`, and every aggregate `OVER (PARTITION BY ... ORDER BY ... ROWS` or `RANGE BETWEEN ...)` |

Not in the engine, and refused with `Invalid function`: `md5`, `sha256`, `mod(a, b)` (write `a % b`), `variance` (write `var_samp` or `var_pop`), `mode`.

## 2. What each way in translates

### The `axialdb` command line and the SDKs

Nothing: the statement is the engine's SQL and runs as written.

### The JDBC driver

The statement is the engine's SQL. JDBC's escapes are processed, as JDBC asks of a driver by default, and only they: `length(s)` outside an escape is the engine's `length`, `{fn LENGTH(s)}` is JDBC's. JDBC's escape functions are ODBC's, so an escape means what it means through the ODBC driver, below.

| Escape | Is |
| --- | --- |
| `{fn f(...)}` | The function `f` with ODBC's meaning, at any depth: `{fn UCASE({fn LEFT(s, 2)})}` |
| `{d '2024-06-01'}`, `{ts '2024-06-01 10:00:00'}` | `DATE '...'`, `TIMESTAMP '...'` |

- `Statement.setEscapeProcessing(false)` sends the statement as written.
- `Connection.nativeSQL(sql)` returns the statement the engine will run.
- A statement without a `{` is never changed.
- Not translated: `{oj ...}`, `{call ...}`, `{escape ...}`.

**Parameters.** A `PreparedStatement` may hold `?` markers. They are numbered in the order of the text, as in ODBC, and the values go with the statement, run as many times as the program likes; a value stays set until it is set again or `clearParameters()`. A parameter means what its literal means in its place, as through the ODBC driver. `setInt`, `setLong` and the other integer setters give an integer; `setDouble` and `setFloat` a floating-point number (`1.1f` is 1.1); `setBigDecimal` a decimal; `setString` text; `setBytes` bytes; `setBoolean` a boolean; `setNull` NULL. `setDate`, `setTime` and `setTimestamp` give the local date or time in the JVM's zone, as JDBC asks, or in the zone of the `Calendar` they are given; `setObject` takes these types and `LocalDate`, `LocalTime` and `LocalDateTime`. Text passed to `setObject` as `Types.DATE`, `TIME` or `TIMESTAMP` is that type. Streams, `Clob` and `Blob` are read whole as text or bytes. A run with a marker that has no value is refused with SQLSTATE 07001. Refused, saying so: a value with a zone or an offset (`OffsetDateTime`, `ZonedDateTime`, `Instant`), `Array`, `Ref`, `RowId` and `SQLXML`. `getParameterMetaData()` gives the count; the engine does not describe the parameters' types.

### The ODBC driver

A tool that writes portable ODBC SQL sends standard SQL with ODBC's escapes, and the driver translates what the engine spells otherwise, as the ODBC specification has a driver do. Double quotes are names. ODBC's scalar functions are read with the meanings of Microsoft's ODBC reference ([string](https://learn.microsoft.com/en-us/sql/odbc/reference/appendixes/string-functions), [numeric](https://learn.microsoft.com/en-us/sql/odbc/reference/appendixes/numeric-functions), [date and time](https://learn.microsoft.com/en-us/sql/odbc/reference/appendixes/time-date-and-interval-functions)), with or without the escape. Where ODBC leaves a meaning to the data source, it is MySQL's, whose names ODBC's are; MySQL's own names (`IF`, `DATE_FORMAT`, `GROUP_CONCAT`, ...) are read as in the [MySQL table](#the-mysql-shim).

| ODBC | Here |
| --- | --- |
| `{fn f(...)}`, at any depth; `{d '...'}`, `{ts '...'}` | The call `f(...)`; `DATE '...'`, `TIMESTAMP '...'` |
| `LENGTH(s)` | Characters, without the trailing blanks (`char_length(rtrim(s))`); `CHAR_LENGTH` counts them all, `OCTET_LENGTH` counts bytes |
| `LOCATE(sub, s [, start])`, `POSITION(sub IN s)` | The first `sub` (at or after `start`), 1 for the first character, 0 when there is none |
| `LEFT`, `RIGHT`, `SUBSTRING(s, start, length)`, `REPEAT`, `REPLACE`, `CONCAT`, `UCASE`, `LCASE`, `LTRIM`, `RTRIM`, `ASCII`, `CHAR_LENGTH`, `OCTET_LENGTH`, `BIT_LENGTH` | As named; a fractional position is rounded; a negative length is the empty string. `CONCAT` is NULL when an argument is |
| `LOG(x)`, `LOG10(x)` | The natural logarithm; base 10 |
| `ABS`, `CEILING`, `FLOOR`, `ROUND(x, n)`, `TRUNCATE(x, n)`, `SIGN`, `MOD`, `POWER`, `SQRT`, `EXP`, `PI`, `SIN`, `COS`, `TAN`, `ASIN`, `ACOS`, `ATAN`, `ATAN2`, `COT`, `DEGREES`, `RADIANS`, `RAND()` | As named; `n` may be negative |
| `YEAR`, `QUARTER`, `MONTH`, `DAYOFMONTH`, `DAYOFYEAR`, `HOUR`, `MINUTE`, `SECOND`, `EXTRACT(field FROM d)` | Whole numbers |
| `DAYOFWEEK(d)`, `DAYNAME(d)`, `MONTHNAME(d)` | 1 for Sunday to 7; English names |
| `WEEK(d)` | The ISO week, 1 to 53, as the reference bounds it: a week starts on Monday, and week 1 is the one holding January 4, so January 1 to 3 can be in week 52 or 53 of the year before. MySQL's `WEEK(d)`, which counts from Sunday and from 0, is not this one |
| `NOW()`, `CURDATE()`, `CURRENT_DATE()`, `CURRENT_TIMESTAMP()` | The engine's clock, in UTC |
| `TIMESTAMPADD(SQL_TSI_x, n, ts)`, `SQL_TSI_SECOND` to `SQL_TSI_YEAR` | `ts` plus `n` of the unit; a week is 7 days, a quarter 3 months |
| `TIMESTAMPDIFF(SQL_TSI_SECOND` to `SQL_TSI_WEEK, a, b)` | Whole units of the time from `a` to `b`, toward zero |
| `TIMESTAMPDIFF(SQL_TSI_MONTH`, `QUARTER`, `YEAR, a, b)` | The calendar boundaries crossed: January 31 to February 1 is one month. ODBC leaves it to the driver; this is the one Tableau's `DATEDIFF` means |
| `CONVERT(x, SQL_BIGINT)`, `SQL_INTEGER`, `SQL_SMALLINT`, `SQL_TINYINT`, `SQL_DOUBLE`, `SQL_FLOAT`, `SQL_REAL`, `SQL_VARCHAR` and the other text types, `SQL_DATE`, `SQL_TIMESTAMP`, `SQL_BIT` | A cast to `BIGINT`, `INT`, `DOUBLE`, `VARCHAR`, `DATE`, `TIMESTAMP`, `BOOLEAN` |
| `IFNULL(a, b)` | As named: `b` when `a` is NULL |

Refused, naming the form: `SQL_TSI_FRAC_SECOND`, and a `CONVERT` to an `SQL_` type not in the table. Refused by the engine as functions it does not have: `INSERT`, `SPACE`, `CHAR`, `SOUNDEX`, `DIFFERENCE`, `CURTIME`, `DATABASE`, `USER`, and `RAND` with a seed.

Parameter markers (`?`) are numbered in the order of the text and sent with the statement. A parameter means what its literal means in its place: the engine binds each value with its own type, so a timestamp beside a `DATE` column compares as a timestamp, as `TIMESTAMP '...'` there does, and text is text, as `'...'` is.

A statement the driver cannot parse as a query (Tableau's temporary-table probes, for one) is sent through the driver's older text steps, which take the braces off and rename a few date parts.

### The MySQL shim

A read of AxialDB tables in MySQL's dialect. The statement is parsed with MySQL's dialect and walked once against this table; what the table does not hold reaches the engine as written and is refused by the engine's message if the engine has no such function. A form the table holds but cannot express is refused by name: `DATE_FORMAT` with `%D` or a week specifier (`%U %u %V %v %X %x`), or with a format that is not a literal; `DATE_ADD` in months or years with an amount that is an expression; `TIMESTAMPDIFF` in months, quarters or years; `GROUP_CONCAT` with `LIMIT`.

| MySQL | The engine runs |
| --- | --- |
| `GROUP_CONCAT([DISTINCT] e [, e2 ...] [ORDER BY ...] [SEPARATOR 's'])` | `string_agg([DISTINCT] e, 's' [ORDER BY ...])`, `','` when no separator is given; several expressions are one `CONCAT`. Both skip NULLs. `DISTINCT` with an `ORDER BY` on another expression is refused by the engine. `group_concat_max_len` does not apply |
| `STD`, `STDDEV`, `VARIANCE` | `stddev_pop`, `var_pop`: MySQL's are the population forms. `STDDEV_SAMP`, `VAR_SAMP` stay |
| `SUM(condition)`, `AVG(condition)` | `SUM(CAST(condition AS INT))`: a comparison counted as 0 and 1 |
| `IF(c, a, b)` | `CASE WHEN c THEN a ELSE b END` |
| `ISNULL(x)` | `x IS NULL` |
| `CONCAT(a, b, ...)` | NULL when any argument is NULL, a literal NULL too, as in MySQL |
| `LENGTH`, `CHAR_LENGTH` | `octet_length` (bytes), `char_length` (characters) |
| `LOCATE(sub, s)` | `strpos(s, sub)` |
| `LOCATE(sub, s, pos)` | The first `sub` at or after `pos`, counted from the start of `s`; 0 when there is none, or when `pos` is before the start or past the end |
| A position or count given to `SUBSTRING`, `MID`, `LEFT`, `RIGHT`, `REPEAT`, `LPAD`, `RPAD` | Rounded to a whole number, as MySQL does: `SUBSTRING(s, 1.6)` starts at 2. A negative count is 0 in `SUBSTRING`, `LEFT`, `RIGHT` and `REPEAT`. Not supported: a negative start, which counts from the end in MySQL (write `RIGHT(s, 3)`), and a negative length in `LPAD` and `RPAD` |
| `LCASE`, `UCASE`, `MID`, `CEILING`, `TRUNCATE`, `SIGN`, `RAND()`, `POW`, `MOD(a, b)` | `lower`, `upper`, `substr`, `ceil`, `trunc`, `signum`, `random`, `power`, `a % b` |
| `LOG(x)`, `LOG(b, x)` | `ln(x)`: MySQL's `LOG` of one argument is the natural logarithm, the engine's is base 10; `log(b, x)` |
| `a DIV b` | `CAST(a / b AS BIGINT)`, bound like `*`, left to right |
| `a XOR b` | `(a) <> (b)`, NULL when either is |
| `s REGEXP p`, `s RLIKE p` | `regexp_like(s, p)`, by the bytes, as `=` and `LIKE` compare |
| `CAST(x AS SIGNED)`, `UNSIGNED`, `DATETIME`; `CONVERT(x, type)`; `CONVERT(x USING cs)` | `BIGINT`, `BIGINT`, `TIMESTAMP`; a cast; `x` |
| `YEAR`, `MONTH`, `QUARTER`, `DAY`, `DAYOFMONTH`, `HOUR`, `MINUTE`, `SECOND`, `DAYOFYEAR` | `CAST(date_part('year', ...) AS BIGINT)` and so on, over `CAST(d AS TIMESTAMP)`: whole numbers, as MySQL's, so `CONCAT(YEAR(d), '-', MONTH(d))` reads `2026-1` |
| `DAYOFWEEK`, `WEEKDAY` | `date_part('dow', ...) + 1` (Sunday is 1); `(dow + 6) % 7` (Monday is 0) |
| `DATE(d)`, `TIMESTAMP(x)`, `LAST_DAY(d)` | `CAST(... AS DATE)`; `CAST(x AS TIMESTAMP)`; the last day of the month as a date |
| `DAYNAME`, `MONTHNAME` | `to_char(..., '%A')`, `'%B'`: English names |
| `DATE_FORMAT(d, 'format')` | `to_char(CAST(d AS TIMESTAMP), format)` with MySQL's specifiers as the engine's: `%i` is the minute, `%M` the month name, `%s` the second, `%c` and `%e` unpadded, `%h` the 12-hour clock, `%r` and `%T` the clock forms, `%f` microseconds, `%W` the day name, `%p`, `%j`, `%w`, `%a`, `%b`, `%y`, `%Y`, `%m`, `%d`, `%H`, `%k`, `%l`, `%I`, `%S`, `%%`. `'%Y'` alone is the year as a number and `'%Y-%m-%d'` a date |
| `STR_TO_DATE(s, 'format')` | `to_timestamp(s, format)` through the same specifiers, a date when the format has no time. The parts of a time the format leaves out are zero, as in MySQL: `STR_TO_DATE('31/01/2026 10', '%d/%m/%Y %H')` is 10:00 |
| `DATE_ADD`, `ADDDATE`, `DATE_SUB`, `SUBDATE` with `INTERVAL n unit` | `d + INTERVAL 'n unit'`, `d - ...`; weeks as days, quarters as months. The sum has the type of `d`, so hours, minutes or seconds added to a `DATE` are lost: write `DATE_ADD(CAST(d AS DATETIME), INTERVAL 1 HOUR)`. `d` is a date or a timestamp: a text is refused (`Cannot coerce arithmetic expression Utf8 + Interval`), so write `DATE_ADD(DATE '2026-01-31', INTERVAL 1 MONTH)`, or `DATE_ADD(CAST(s AS DATE), ...)`. An amount that is an expression, as in Tableau's and Superset's week `DATE_SUB(d, INTERVAL (DAYOFWEEK(d) - 1) DAY)`, is seconds arithmetic on the epoch for the units up to a week; in months or years it is refused. A `d` that is a `DATE_FORMAT`, as in Tableau's `ADDDATE(DATE_FORMAT(d, '%Y-%m-01 00:00:00'), INTERVAL 0 SECOND)`, is the `date_trunc` the format means (year, month, day, hour, minute patterns), or the text read back as a timestamp |
| `DATEDIFF(a, b)` | Days between the date parts, `a - b` |
| `TO_DAYS(d)`, `FROM_DAYS(n)` | MySQL's day numbers, `TO_DAYS('1970-01-01')` being 719528. Tableau writes its `DATEDIFF` in days and its week truncation with them |
| `TIMESTAMPDIFF(unit, a, b)` for `SECOND` to `WEEK` | `b - a` in whole units, toward zero |
| `UNIX_TIMESTAMP(d)`, `UNIX_TIMESTAMP()`, `FROM_UNIXTIME(n)`, `FROM_UNIXTIME(n, 'format')` | The seconds since the epoch of `d` read as local time in the session's zone (a `TIMESTAMP` column gives the instant it holds), `to_unixtime(now())`, `from_unixtime(n)` shown in the session's zone, `to_char` of that. See [time zones](reads.md#answers-follow-the-engine) |
| `CURDATE()`, `UTC_DATE()`; `NOW()`, `SYSDATE()`, `UTC_TIMESTAMP()`, `LOCALTIME`, `LOCALTIMESTAMP`, `CURRENT_TIMESTAMP` | `session_date()`, `current_date()`; `now()` for `UTC_TIMESTAMP()`, `session_now()` for the others. The clock is the session's local time, as in MySQL; `UTC_DATE()` and `UTC_TIMESTAMP()` are UTC |
| `"text"` | `'text'`: double quotes are a string in MySQL, a name in the engine |
| `# comment` | Dropped |
| `db.table` on an AxialDB table | `table`: the engine knows it by its own name |

Grafana's `$__timeFilter` and `$__timeGroup` macros expand to `UNIX_TIMESTAMP`, `FROM_UNIXTIME` and `DIV`, and run through this table. Tableau's, Superset's and Metabase's date grains are `DATE_FORMAT`, `ADDDATE` of it, `DATE_SUB` by `DAYOFWEEK`, `STR_TO_DATE` of a `CONCAT`, `YEAR`, `MONTH`, `DAYNAME` and `DATE`, all in it.

A statement MySQL's dialect cannot parse at all (`SOUNDS LIKE`, for one) is sent through the older, smaller rewrite instead and the engine answers or refuses it. The plugin notes such a statement in MySQL's error log, `AxialDB: the statement was sent through the text rewrite, MySQL's dialect did not parse it: ...`, at the information level: set `log_error_verbosity = 3` to see it, and send us the line if it names a form a BI tool writes.

### The Postgres extension

Postgres has already parsed and planned the statement, and the extension writes the engine's statement from that plan, so most functions arrive under the engine's names. What it renames: `extract` to `date_part`, `position` to `strpos`, `ceiling` to `ceil`, `sign` to `signum`, `every` to `bool_and`, `variance` to `var_samp` (Postgres's is the sample form), `mod(a, b)` to `a % b`, `div(a, b)` to `CAST(a / b AS BIGINT)`. A date or timestamp constant goes with its type, so `d >= DATE '2026-02-15' - INTERVAL '1 month'` and `DATE '2026-02-15' - 30` are read as in Postgres; a date minus a date is a number of days. `percentile_cont(f) WITHIN GROUP (ORDER BY x)` goes as it is; the other ordered-set aggregates are refused. A cast written as a call, as `date(created_at)`, goes as the cast (`created_at::date`, in the session's zone). An aggregate that returns an array (`array_agg`) is refused: the engine's list is not an array Postgres reads, and MySQL's `JSON_ARRAYAGG` is refused the same way. A function outside `pg_catalog`, a set-returning or variadic call, and the forms [listed as refused](reads.md#what-is-refused) are refused. `to_char` with a Postgres template is translated word by word (`YYYY`, `MM`, `DD`, `HH24`, `MI`, `SS`, `Mon`, `FMDay` and the others [reads.md](reads.md) lists); a template word with no form in the engine refuses the read and is named.

## 3. One function, every way in

The common functions side by side. A dash: that way in has no such spelling, or it is refused.

| The engine | MySQL shim | ODBC / JDBC escape | Postgres |
| --- | --- | --- | --- |
| `upper(s)`, `lower(s)` | `UPPER`, `UCASE`; `LOWER`, `LCASE` | `{fn UCASE(s)}`, `{fn LCASE(s)}` | `upper`, `lower` |
| `char_length(s)` | `CHAR_LENGTH(s)` | `{fn CHAR_LENGTH(s)}`; `{fn LENGTH(s)}` without trailing blanks | `char_length`, `length` |
| `octet_length(s)` | `LENGTH(s)` | `{fn OCTET_LENGTH(s)}` | `octet_length` |
| `strpos(s, sub)` | `LOCATE(sub, s)`, `INSTR(s, sub)` | `{fn LOCATE(sub, s)}`, `{fn POSITION(sub IN s)}` | `position(sub IN s)`, `strpos` |
| `substr(s, p, n)` | `SUBSTRING`, `MID` | `{fn SUBSTRING(s, p, n)}` | `substr`, `substring` |
| `concat(a, b)` (skips NULLs) | `CONCAT` (NULL if any is) | `{fn CONCAT(a, b)}` (NULL if any is) | `concat` (skips NULLs) |
| `string_agg(e, sep)` | `GROUP_CONCAT(e SEPARATOR sep)` | — | `string_agg` |
| `ceil(x)`, `trunc(x, n)`, `signum(x)` | `CEILING`, `TRUNCATE`, `SIGN` | `{fn CEILING(x)}`, `{fn TRUNCATE(x, n)}`, `{fn SIGN(x)}` | `ceiling`, `trunc`, `sign` |
| `ln(x)` | `LOG(x)`, `LN(x)` | `{fn LOG(x)}` | `ln` |
| `log10(x)`, `log(x)` | `LOG10(x)` | `{fn LOG10(x)}` | `log10`, `log` |
| `a % b` | `MOD(a, b)`, `a % b` | `{fn MOD(a, b)}` | `mod`, `%` |
| `CAST(a / b AS BIGINT)` | `a DIV b` | — | `div(a, b)` |
| `stddev_pop`, `var_pop` | `STD`, `STDDEV`, `VARIANCE` | — | `stddev_pop`, `var_pop` |
| `var_samp` | `VAR_SAMP` | — | `variance`, `var_samp` |
| `CASE WHEN c THEN a ELSE b END` | `IF(c, a, b)` | — | `CASE` |
| `coalesce(a, b)` | `IFNULL`, `COALESCE` | `{fn IFNULL(a, b)}` | `coalesce` |
| `date_part('year', d)` | `YEAR(d)` (whole) | `{fn YEAR(d)}`, `{fn EXTRACT(YEAR FROM d)}` | `extract`, `date_part` |
| `date_part('dow', d) + 1` | `DAYOFWEEK(d)` | `{fn DAYOFWEEK(d)}` | `extract(dow ...) + 1` |
| `date_part('week', d)` (ISO) | — (refused: MySQL's `WEEK` counts from Sunday) | `{fn WEEK(d)}` | `extract(week ...)` |
| `to_char(d, '%Y-%m')` | `DATE_FORMAT(d, '%Y-%m')` | — | `to_char(d, 'YYYY-MM')` (translated) |
| `to_char(d, '%A')`, `'%B'` | `DAYNAME`, `MONTHNAME` | `{fn DAYNAME(d)}`, `{fn MONTHNAME(d)}` | — |
| `d + INTERVAL '1 month'` | `DATE_ADD(d, INTERVAL 1 MONTH)` | `{fn TIMESTAMPADD(SQL_TSI_MONTH, 1, d)}` | `d + INTERVAL '1 month'` |
| whole months between | — (refused) | `{fn TIMESTAMPDIFF(SQL_TSI_MONTH, a, b)}` (boundaries) | — |
| `CAST(x AS BIGINT)` | `CAST(x AS SIGNED)` | `{fn CONVERT(x, SQL_BIGINT)}` | `x::bigint` |
| `now()`, `current_date` | `NOW()`, `CURDATE()` | `{fn NOW()}`, `{fn CURDATE()}` | `now()`, `current_date` |
| `DATE '2024-06-01'` | `DATE '2024-06-01'` | `{d '2024-06-01'}` | `DATE '2024-06-01'` |
