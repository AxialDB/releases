# Reading AxialDB tables: what runs where

AxialDB tables are analytical tables, made for one purpose. A read of one is a `SELECT` over AxialDB tables alone, and the engine runs it whole: the host plans nothing of it and reads no row of it. That is where the speed comes from, and it is the only way an AxialDB table is read: the host never runs such a statement itself. The same rule holds from `mysql`, `psql`, a driver, a BI tool, and the `axialdb` command line.

**The dialect.** The engine's SQL is Apache DataFusion's. From the `axialdb` command line (`axialdb query`) a statement is written in that dialect and runs as written. From a host or a driver it is written in that host's or driver's dialect, and its spelling of a function the engine has under another name is put into the engine's spelling before the engine runs it. That is a change of spelling, never of meaning: the answer is the engine's either way (see "Answers follow the engine"). The language, and what each way in translates, is [SQL in AxialDB](sql-dialect.md). A shim is not the host's full dialect: what is neither the engine's SQL nor in that page's lists is not supported. A create is the other way round: its `SELECT` is the host's, run by the host, in the host's dialect.

This page is the same for MySQL and Postgres.

## What the engine runs

Everything it can plan (Apache DataFusion): filters, expressions, `GROUP BY`, `HAVING`, aggregates with `FILTER` and their own `ORDER BY`, `DISTINCT`, `ORDER BY`, `LIMIT` and `OFFSET`, windows with their frames, `WITH` (also recursive), subqueries in `FROM`, `EXISTS`, `IN (SELECT ...)` and scalar subqueries, `UNION`, `UNION ALL`, `INTERSECT`, `EXCEPT`, and joins between AxialDB tables. On Postgres also `DISTINCT ON`, `GROUPING SETS`, `ROLLUP`, `CUBE`, and `GROUPING()`.

**Parameters** go to the engine with the statement: a prepared statement (`PREPARE`/`EXECUTE`, `?` on MySQL, `$1` on Postgres) and the parameters a driver binds (JDBC, ODBC, psycopg, Npgsql). A bound value is read as its literal in that place would be: text given for a date column is that date, and a date, a time, or a timestamp bound as one keeps its type, so a timestamp beside a `DATE` column compares as a timestamp, as `TIMESTAMP '...'` there does. The answer comes back in the form the client asked for: as text to the mysql client and to SQL-level `PREPARE`, and in MySQL's binary form, each value in its column's type, to a driver that prepares on the server (Tableau's MySQL connector, Java with `useServerPrepStmts`, Go with parameters).

To see it: on Postgres, `EXPLAIN` shows `Custom Scan (AxialDB)` at the top with the statement the engine ran, placeholders included.

## What is refused

A statement the engine does not run fails at once, with `AxialDB: the engine runs every read of an AxialDB table, and cannot run this one:` and the reason, which is the engine's own message when the engine refused it. The host never runs it instead. Refused on both hosts:

- **A statement that mixes an AxialDB table with a table or a view of the host.** The message names the host's table. Join such data in the engine, from a snapshot of the host's table, or in the client.
- **Anything that is not a `SELECT`**: `INSERT ... SELECT` from an AxialDB table into a host table, `CREATE TABLE ... AS SELECT` from one, `UPDATE` or `DELETE` that read one, `SELECT ... INTO` (MySQL), `SELECT ... FOR UPDATE`, `COPY ... TO` of the table (Postgres). To move an answer into a host table, run the `SELECT` and load its rows.
- **A function, an operator, or a form only the host has**, with the engine's message, for example `Invalid function 'pg_column_size'`. A host's spelling of what the engine has under another name is rewritten first ("Host functions the shim rewrites", below).
- **A select list with one name twice**, such as `SELECT *, id FROM t`: the engine asks for unique names (`Projections require unique expression names`). Alias one of them.
- **MySQL:** a user or system variable (`@name`) in the statement, and a statement inside a stored routine.
- **Postgres:** a session whose `TimeZone` is an offset other than zero (`+05:00`, which Postgres reads west of UTC; use a zone name), `CURRENT_TIME` and `LOCALTIME`, a cast of text to `timestamptz`, `AT TIME ZONE`, `SIMILAR TO` (use `~`), `regexp_match` (use `~`, or `regexp_replace`), a date plus an untyped `NULL`, `to_date` and `to_timestamp` with a Postgres template (the engine's form runs: `to_date(s, '%d/%m/%Y')`), a table under row-level security or a security barrier view, `LATERAL`, `TABLESAMPLE`, a function or `VALUES` in `FROM`, `LIMIT WITH TIES`, a `LIMIT` or an `OFFSET` that is neither a constant nor a parameter of a whole-number type, `ALL (SELECT ...)`, `ANY` with an operator other than `=`, a window frame with `EXCLUDE`, and `WITH ... SEARCH` or `CYCLE`.

`pg_dump` keeps working: an AxialDB table is dumped without its rows, and `ANALYZE` on Postgres sees none. `mysqldump` reads the table as any client does, so its dump holds the rows the engine returns, with the engine's meaning; restoring such a dump is refused at the table, since an AxialDB table takes no rows. Skip these tables with `--ignore-table`, and make them again with `axialdb create-tables`.

## Answers follow the engine

A statement the engine runs means what it means in the engine, not in your host. We do not try to reproduce each host's meaning: guessing it on every host would be worse than one stated rule.

| | MySQL | Postgres | The engine |
| --- | --- | --- | --- |
| Text compare | By the column's collation, usually any case: `status = 'SHIPPED'` matches `shipped` | By the collation | By the bytes: `'SHIPPED'` does not match `shipped` |
| Text order | By the collation | By the collation | By the bytes: `Banana` before `apple` |
| `1 / 2` on whole numbers | `0.5000` | `0` | `0`, which MySQL shows at the scale it gives the column: `0.0000` |
| A number made whole: `CAST(x AS SIGNED)`, `x::bigint`, `extract(epoch from t)::bigint` | A decimal rounded half away from zero (`2.5` is `3`, `-2.5` is `-3`); a `DOUBLE` to the nearest even (`2.5` is `2`, `3.5` is `4`) | As MySQL | Toward zero: `2.5` is `2`, `-2.5` is `-2`. For a decimal, `ROUND(x)` before the cast gives the host's answer (measured 2026-12-16 on MySQL 9.7.2 and Postgres 17). For a `DOUBLE` it does not: the engine's `ROUND` takes half away from zero, so `ROUND(2.5)` is `3` |
| A number written with a decimal point: `0.1`, `2.5` | A decimal: `0.1 + 0.2 = 0.3` is true | A decimal (`numeric`), as MySQL | A `DOUBLE`: `0.1 + 0.2` is `0.30000000000000004`, so `0.1 + 0.2 = 0.3` is false. A comparison with a decimal column holds (`price = 1.05` finds 1.05), but arithmetic with one gives a `DOUBLE`: `price + 0.1` is `1.1500000000000001` for 1.05. `CAST(0.1 AS DECIMAL(10,2))` keeps it a decimal (measured 2026-12-16, MySQL 8.4) |
| `UPPER('ß')` | `ß`: `UPPER('Größe')` is `GRÖßE` | `ß` | `SS`: `GRÖSSE` |
| A column named twice in the output: `SELECT *, price FROM t` | Two columns named `price` | As MySQL | Refused: "Projections require unique expression names". Give the second its own name: `SELECT *, price AS price2` |
| `NULL` in `ORDER BY` | First when ascending | Last when ascending | Last when ascending. Postgres asks for what its statement means, so its order stays; MySQL's does not |
| `ORDER BY` inside a subquery the outer statement does not order | Not kept | Usually kept: `string_agg` over a sorted subquery comes out sorted | Not kept. Write the order where it matters: `string_agg(word, ',' ORDER BY word)` |
| Hours added to a date: `d + INTERVAL '1 hour'`, `DATE_ADD(d, INTERVAL 1 HOUR)` | A timestamp, 01:00 | A timestamp, 01:00 | The date, unchanged: a date plus an interval is a date. For the time to count, make `d` a timestamp first: `CAST(d AS DATETIME)`, `d::timestamp` |
| A division by zero | `NULL`, with a warning | An error | An error on whole numbers and decimals, infinity on a `DOUBLE`. Write `a / NULLIF(b, 0)` |
| `a \|\| b` | OR, unless `PIPES_AS_CONCAT` is set | The texts joined | The texts joined |
| `regexp_replace(s, p, r)` | Every match | The first match | The first match |
| `SUBSTRING(s, -3, 2)` | Counted from the end | Counted from before the start | As Postgres |
| A timestamp made text: `CONCAT('at ', t)`, `t::text` | `2026-01-31 10:00:00` | As MySQL | `2026-01-31T10:00:00`. For another form, `DATE_FORMAT` or `to_char` |
| `extract(second FROM t)` | Whole seconds | With the fraction: `12.5` | Whole seconds: `12` |
| `t1 - t2` on timestamps | A number made of the digits | An interval | An interval, which MySQL shows as `PT3600S`. Use `TIMESTAMPDIFF` |
| `TIMESTAMP '9999-12-31 00:00:00'`, a date before 1677 beside a timestamp | Compared | Compared | The engine's `TIMESTAMP` holds the years 1677 to 2262, and a constant outside them is refused beside a timestamp. A `DATE` column compares with any date. Through the Postgres extension a timestamp constant of any year works |
| Decimal results, such as `AVG` | The host's digits | The host's digits | The value within 1e-9 of the host's, possibly with fewer or other trailing digits |
| Text beside a date: `CAST(created_at AS DATE) < '2026-01-10 12:00:00'` | Compared as a `DATETIME`: January 10 counts | The text read as a date: January 10 does not count | The text read as a date, as Postgres reads it. For the time to count, write `TIMESTAMP '2026-01-10 12:00:00'` or bind a timestamp; a MySQL user variable holds a date as text, so `EXECUTE ... USING @t` is text here |
| `to_char(d, format)` | No such function | Template words: `'YYYY-MM-DD HH24:MI:SS'`, `'Mon'`, `'FMDay'` | `%` specifiers, as `strftime`: `'%Y-%m-%d %H:%M:%S'`, `'%b'`, `'%A'`. Through the Postgres extension a template is translated (`YYYY`, `YY`, `MM`, `DD`, `HH24`, `HH12`, `HH`, `MI`, `SS`, `MS`, `US`, `Mon`, `FMMonth`, `Dy`, `FMDay`, `DDD`, `IW`, `AM`/`PM`, quoted text), and a read with any other template word is refused with the word named. Through the CLI, the SDK, ODBC and JDBC the template is the engine's, and a Postgres template there is read as literal text. Names are English |

**Time zones.** A read through a host's session means that session's zone, by the host's rules: a MySQL `TIMESTAMP` is local time in `time_zone`, and `NOW()` and `CURDATE()` are the session's; a Postgres `timestamptz` is an instant shown in `TimeZone`, and `now()`, `CURRENT_DATE`, and casts between `date`, `timestamp` and `timestamptz` mean that zone. Through the CLI, the SDK, ODBC and JDBC the session is UTC. Every read has the engine's session functions, which mean the read's zone: `session_now()`, `session_date()`, `session_instant(t)` (a local time as an instant), `session_local(i)` (an instant's local time), and `utc_instant(t)` (a UTC time as an instant); in UTC they are `now()`, `current_date`, and the value itself. Every "now" of a statement is one instant, the statement's start, as in MySQL and Postgres: `TIMESTAMPDIFF(MINUTE, UTC_TIMESTAMP(), NOW())` in a zone five hours behind UTC is `-300`.

Decimal answers are equal within a relative tolerance of 1e-9, which is what our tests hold them to. A value that must be exact to the last digit should be a stored column, not computed in a read.

## Host functions the shim rewrites

A host's spelling of what the engine has under another name is put into the engine's spelling before the statement is sent; the answer is the engine's. What each way in translates, the MySQL shim's table, the Postgres extension's names, the ODBC driver's escapes and scalar functions, and JDBC's escapes, is in [SQL in AxialDB](sql-dialect.md#2-what-each-way-in-translates), with the engine's own functions first.

**To get a host's meaning, ask for it:**

- In a snapshot table, in the create's query: store `LOWER(status)`, or `CAST(n AS DECIMAL(18,4))`.
- In a live table, in the read: `WHERE LOWER(status) = 'shipped'`, or `CAST(n AS DECIMAL(18,4)) / 2`. A live table's query cannot hold functions or casts yet. A BI tool that writes its own SQL cannot do this: keep its data in a snapshot table or normalize the column in the source.

## Views

AxialDB tables are not read through views: the table already is one. `CREATE VIEW` over an AxialDB table is refused on MySQL and Postgres. Change the table's query with `create-table`, or write a query.

A view left over a name that was later made again as an AxialDB table is not supported. MySQL keeps such a view when its table is dropped. It may return rows or an error, and no release promises which. Drop it.

## Many report users at once

Every way in shares one engine: the command line, ODBC, JDBC, and each host's shim. The engine runs users' queries on threads of their own, so a load of reads does not hold the capture of the sources, the applying of their changes, or new connections.

**Places.** At most `[engine] max_concurrent_queries` users' queries run at once. Not set, it is half the processors the engine sees, at least 2; `0` is no limit. The next queries wait for a place, in the order they asked.

**The queue.** A query that waited `[engine] max_queue_seconds` (60 when not set) for a place is refused: `engine busy: N queries are running, the most at once ([engine] max_concurrent_queries); this one waited 60 seconds for a place ([engine] max_queue_seconds)`.

```toml
[engine]
# How many users' queries run at once (not set: half the processors).
max_concurrent_queries = 8
# How long a query waits for a place before it is refused.
max_queue_seconds = 60
```

Both are read at the engine's start.

**Connections.** At most `[engine] max_connections` connections are open at once, from the shims, the command line, ODBC, and JDBC together. Not set, it is 4096; `0` is no limit. A connection costs the engine little (the queries' cost is bounded by the places above), so the limit only stops a client that opens connections without end. One past it may still ask the engine's state, list its tables, cancel a query, and drop a table, so the command line still works on a full engine; anything else is refused until the count falls under the limit: `the engine has 4096 connections open, the most it allows ([engine] max_connections). Close connections that are not in use, or raise the limit.` MySQL gives it as error 1815 and Postgres as SQLSTATE `53300`, both with `AxialDB: ` in front.

**Memory.** All queries together may hold `[engine] query_memory_limit_mb` MiB in hash tables, sorts, and aggregations; sorts and aggregations spill to disk, and other work fails with a message naming the setting. Not set, it is half the machine's memory, and on Linux half of the engine's cgroup's limit when that is lower (a container, or a systemd slice with `MemoryMax`); `0` is no limit.

**What the engine's memory depends on.** The engine's memory follows its use:

- **The live tables:** how many there are and how large. The engine keeps the index of a live table's rows in memory, up to 64 MB for each live table and for each joined table a live join keeps a copy of, so that a change is applied without reading the index from disk again.
- **The changes:** the recent ones of each source stay in memory, up to 256 MB a source (`[engine] change_log_memory_budget_bytes`); older ones are read from disk.
- **The queries:** how many run at once, and how much they sort, group, and join. This is the part `query_memory_limit_mb` limits; the tables' part comes on top of it.

The engine keeps memory it has used, ready for the next change and the next query. So its memory rises as tables are created and as the first reports run, eases when the load stops, and settles at a level that fits the installation, above the one it started with. To size a machine, run your own tables and a normal day's reports on it.

**An example, measured 2026-12-16.** The engine and its three sources (MySQL, PostgreSQL, MongoDB) shared one Linux machine with 10 processors and 14 GB. It held 313 live tables, 10 of them stars, while the sources took about 6 small transactions a second between them. Each report user opened a dashboard of 2 to 4 queries, 3 at a time, read it for 10 to 30 seconds, and opened the next.

| Users at once | Queries a second | Dashboard time, median | 95th percentile |
|---|---|---|---|
| 1 | 0.2 | 19 ms | 25 ms |
| 100 | 16.5 | 21 ms | 27 ms |
| 400 | 67 | 21 ms | 30 ms |
| 800 | 132 | 36 ms | 255 ms |

With the default places (5 on that machine), no query was refused and none failed. The live tables stayed about 1 second behind their sources at every step, as with no readers. At 800 users the processors were busy and queries waited for a place. With 10 places, 800 users waited longer, not less: 943 ms at the 95th percentile. More places share the same processors more thinly. Your figures depend on your machine, your tables, and your queries.

On the same machine and tables, with 100 users and fewer changes, the engine used 3 to 5 GB of memory while the reports ran and about 2 GB when everything was quiet.

