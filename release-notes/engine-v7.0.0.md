## AxialDB 7.0.0 - engine

| Zip | Build-ID | SHA256 |
|-----|----------|--------|
| `axialdb-engine-7.0.0-windows-x64.zip` | `20261224-001` | `f230802b8afed5e87d0095befe875da9014aec9bb9711cf87938fb68888a9cbe` |
| `axialdb-engine-7.0.0-linux-x64.zip` | `20261224-001` | `8f4575c36fe9c60bcdb569483dbed26ac7d04f4088ac113116da83b8fd8788eb` |

**Released:** 2026-12-24

Free for 5 tables, 2 of them live. It does not expire. [Terms of use](https://github.com/AxialDB/releases/blob/engine/v7.0.0/TERMS.md).

### Install

[Windows install guide](https://github.com/AxialDB/releases/blob/engine/v7.0.0/engine/windows/README.md) · [Linux install guide](https://github.com/AxialDB/releases/blob/engine/v7.0.0/engine/linux/README.md)

To create and query AxialDB tables from inside a database server as well, add the shim package of the same version for that server: [`mysql/9.7/v7.0.0`](https://github.com/AxialDB/releases/releases/tag/mysql/9.7/v7.0.0) for MySQL 9.7, [`postgres/v7.0.0`](https://github.com/AxialDB/releases/releases/tag/postgres/v7.0.0) for PostgreSQL 17 and 18. Both are optional.

### What is new in 7.0.0

- **PostgreSQL is a source.** PostgreSQL 17.5 or newer, and 18, is a `[sources.<name>]` entry with `kind = "postgres"`, beside MySQL servers and MongoDB replica sets, and one query can join tables from all of them. Snapshot tables need one account with `SELECT`; live tables follow the server's logical replication stream and need `wal_level = logical` and a second account with `REPLICATION`. `axialdb enable-live --source <name> --schema <db>.<schema>` gives the watched tables `REPLICA IDENTITY FULL` and the publication `axialdb`, or prints the statements when its account may not. The engine alone is enough, also on a managed service; the extension in the Postgres shim package is optional.
- **Snowflakes.** A dimension of a live star may hang from another dimension, at any depth (an employee's department, its location, the location's region), and a table may be joined at more than one place.
- **Partitions.** A live table over a partitioned table follows partition statements on MySQL and PostgreSQL. Dropping, truncating, or detaching the oldest partition on a schedule keeps the table: those rows leave it and it stays `healthy`. Statements that move rows (`EXCHANGE`, `REORGANIZE`, `ATTACH`) make the engine read the partitions concerned again; statements that move every row (`COALESCE`, `PARTITION BY`, `REMOVE PARTITIONING`) read the whole table again, and the table answers as it was meanwhile. Stars follow them on their fact table and their dimensions.
- **XA and two-phase transactions.** The rows of a MySQL XA transaction reach a live table at `XA COMMIT`, and of a PostgreSQL prepared transaction at `COMMIT PREPARED`; a rollback never reaches it.
- **Failover.** A MySQL or PostgreSQL source may list every server of its replication group (`hosts`, `capture_hosts`). The engine follows a switchover or a failover by itself, and goes on from the same position when nothing was lost. When the new main server lacks changes the engine had applied, each live table over one table is read again and refuses queries until then (`rescanning`); a star stops and says to create it again. MySQL's `replicate_ddl = true` writes the definitions of the source's AxialDB tables into the binlog, so that a promoted replica has them.
- **More changes followed.** `TRUNCATE TABLE` on a source empties the live table, which stays `healthy` (it failed before). An `UPDATE` that changes a primary key is followed.
- **When the source no longer has the changes the engine needs**, the engine reads the live table again, and the table answers as it was meanwhile (`rereading`): on MySQL when no server it may read still has the binary logs, on PostgreSQL when its replication slot is lost (invalidated by `max_slot_wal_keep_size`, or dropped by a platform), on MongoDB when the engine was down longer than the oplog keeps (that failed the tables before). A star stops and says to create it again. Otherwise the engine resumes from its position after a restart, as before: the GTID set, the replication slot, the resume token.
- **More MySQL columns in live tables.** `JSON`, `ENUM`, and `SET` may be selected, as text. Text in `latin1`, `cp1251`, `gbk`, `cp932`, and the other character sets listed in `live-tables.md` is converted exactly. A `MEMORY` source table is accepted.
- **Folding.** A live table keeps the rows its changes replaced beside its base, and folds them in once they reach 1% of the table (`[engine] live_fold_hidden_pct`): when it has been quiet for a minute (`live_fold_idle_secs`), and at the latest at the hourly pass. Reads stay within about 25-30% of a folded table's speed. `axialdb.tables` shows `unfolded_pct` and `last_fold`.
- **Creates return early.** A live create returns as soon as its rows are received, so the session is free for other work. The table answers queries once its status is `healthy`; until then a read is refused, and the status shows how far it is (`catching_up 40%`).
- **Statuses.** `opening`: after a start the engine opens its live tables one at a time, smallest first, and a query on one not yet open opens it and answers. `rereading` and `rescanning`, with the reason, are described above. A status says "Drop it and create it again." only when the table cannot recover by itself. A create whose source stops answering while it copies fails and says to run it again. A second create of a name that is still being created is refused at once.
- **SQL.** The engine's SQL is Apache DataFusion's. `SUBSTRING`, `SUBSTR`, `EXTRACT(... FROM ...)`, and `POSITION(... IN ...)` now work. What each way in may write and what it translates is in the new [sql-dialect.md](https://github.com/AxialDB/releases/blob/engine/v7.0.0/engine/linux/sql-dialect.md); what a read runs on and what is refused is in the new [reads.md](https://github.com/AxialDB/releases/blob/engine/v7.0.0/engine/linux/reads.md).
- **Time zones.** A read through a MySQL or PostgreSQL session means that session's time zone; through the command line, ODBC, and JDBC it is UTC. Every "now" of a statement is one instant.
- **ODBC.** ODBC's escapes (`{fn ...}`, `{d ...}`, `{ts ...}`) are translated at any depth, as Tableau and Power BI nest them, and ODBC's scalar functions have the meanings of Microsoft's ODBC reference. Statements may hold `?` parameters bound with `SQLBindParameter`. One-argument `LOG` is the natural logarithm (it was base 10), and `CONCAT` with a literal `NULL` is `NULL`.
- **JDBC.** `PreparedStatement` takes `?` parameters. JDBC's escapes are translated; a statement without a brace is not touched.
- **Connections.** At most 4096 connections are open at once (`[engine] max_connections`; `0` is no limit). On a full engine the command line still shows its state, lists tables, cancels a query, and drops a table.
- **Query memory.** Not set, `[engine] query_memory_limit_mb` is half the machine's memory, and on Linux half of the container's or the systemd slice's limit when that is lower.
- **Unused tables stay.** The shipped config keeps a table that nobody reads (`[retention] unused_days = 36500`). The config of 6.0.0 has 30: a table that no query has read for 30 days is deleted. Change it when you upgrade, step 4 below.
- **Linux service.** The unit gives a stop 10 minutes (`TimeoutStopSec=600`): a stop under load closes every table, and an engine killed before that repairs each table's index at its next start. It also turns transparent huge pages off for the engine, which was slower and larger with them.

### Changes that refuse what 6.0.0 accepted

- **Joins in a live table** are on two whole numbers or two text columns. A join on `DATE`, `DATETIME`, `TIMESTAMP`, `DECIMAL`, `DOUBLE`, or `BOOLEAN` is refused.
- **A literal compared with a `TIMESTAMP` column** in a live table's `WHERE` carries its zone (`'2026-01-31 14:00:00+05:00'`). A date alone, or a time without a zone, is refused: a table outlives the session that made it, and that session's zone with it.
- A live create from a temporary table is refused.

### Upgrading from 6.0.0

The 7.0.0 engine refuses the 6.0.0 MySQL plugin: upgrade the engine and the MySQL shim together. The install guide of your system has the commands.

1. With 6.0.0 still running, save the table definitions: `axialdb export-tables > tables.json`.
2. Check the file's live queries against the changes above, and change any join or `TIMESTAMP` literal they refuse.
3. Drop every AxialDB table: in MySQL, `DROP TABLE` of each; for the others, `axialdb drop-table`.
4. Stop MySQL and the engine. Install this package, its ODBC and JDBC drivers too, and, on each MySQL server with the plugin, the MySQL shim package of 7.0.0. The 6.0.0 config is read as it is, and the new keys are optional; set `unused_days = 36500` under `[retention]` in it.
5. Start the engine, then MySQL, and `axialdb create-tables < tables.json`.

### Upgrading from 5.0.0

Tables made by 5.0.0 are not read. With 5.0.0 still installed, drop every AxialDB table. Then stop MySQL and the engine, empty the engine's data folder, install 7.0.0, write the new config from the one in the zip (the `[cdc]` section of 5.0.0 is now a `[sources.<name>]` entry), and create the tables again.
