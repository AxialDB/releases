## AxialDB 7.0.0 - Postgres shim for PostgreSQL 17 and 18

| Zip | Build-ID | SHA256 |
|-----|----------|--------|
| `axialdb-postgres-shim-7.0.0-windows-x64.zip` | `20261223-003` | `f5de1d71f3b1bdc7ab4a5e7ae9f24d5bb3868abc3eae606e4d52fe5c96f1b28f` |
| `axialdb-postgres-shim-7.0.0-linux-x64.zip` | `20261223-003` | `c520f8c5925780c4b6efc2dcaf0ce1506152c7ec4517710ed3c43341af3090ac` |

**Released:** 2026-12-24

New in 7.0.0. The AxialDB extension for PostgreSQL 17.5 or newer and 18: create and query AxialDB tables from inside PostgreSQL with `CREATE TABLE ... USING axialdb AS SELECT` and ordinary `SELECT`. It needs the AxialDB engine of the same version, from the [`engine/v7.0.0`](https://github.com/AxialDB/releases/releases/tag/engine/v7.0.0) release. Free within the engine's caps: 5 tables, 2 of them live. [Terms of use](https://github.com/AxialDB/releases/blob/postgres/v7.0.0/TERMS.md).

The package is optional. Without it the engine still makes snapshot and live tables from a PostgreSQL server, with the `axialdb` command line, and they are queried through the engine (the command line, ODBC, JDBC). That is also the way on a managed service such as RDS, Cloud SQL, or Azure, which does not load custom extensions.

### Install

Install the engine first, and give this server a `[sources.<name>]` entry there (the engine guide, "Connect a PostgreSQL server"). Then: [Windows guide](https://github.com/AxialDB/releases/blob/postgres/v7.0.0/postgres/windows/README.md) · [Linux guide](https://github.com/AxialDB/releases/blob/postgres/v7.0.0/postgres/linux/README.md)

Requires PostgreSQL 17.5 or later, or 18, 64-bit, that you run yourself: on Linux x86_64 with glibc 2.35 or newer, on Windows the EDB build. 17.5 fixed a loss of data in logical decoding that nothing can detect from outside, so 17.0 to 17.4 are not supported. The zip has one library for each major version; pick the one `SHOW server_version` reports. No restart is needed: the extension is loaded with `session_preload_libraries`.

### What it does

- **Snapshot and live tables from psql.** `CREATE TABLE sales.orders_lv USING axialdb WITH (live) AS SELECT ...` makes a live table that follows its source tables through logical replication; without `WITH (live)` the table is a snapshot. `WITH (live, schema = 'reporting')` puts it into another schema of the engine. `DROP TABLE` removes both the PostgreSQL table and the engine's. A live create returns as soon as its rows are received; `axialdb.cdc_status('<table>')` shows when the table is `healthy` and answers queries. Commit the create before you read the table.
- **Every read of an AxialDB table runs in the engine, whole.** A `SELECT` over AxialDB tables alone is planned and answered by the engine, also `DISTINCT ON`, `GROUPING SETS`, `ROLLUP`, and `CUBE`; `EXPLAIN` shows `Custom Scan (AxialDB)` with the statement the engine ran. Parameters (`$1`, and those psycopg and Npgsql bind) go to the engine with the statement. The session's `TimeZone` holds in every read.
- **The SQL is the engine's**, not the whole of Postgres's dialect: a Postgres form outside the engine's SQL and the listed translations is refused, or has the engine's meaning. Run a report's statements on both tables and compare before you move it.
- **Refused, with the reason:** a statement that mixes an AxialDB table with a PostgreSQL table or view, anything other than a `SELECT` that reads one (`INSERT ... SELECT`, `COPY ... TO`), a view over one, a table under row-level security, `LATERAL`, `TABLESAMPLE`, and the other forms listed in the engine's `reads.md`.
- **The same table everywhere.** A table created here is also a table of the engine: the command line, ODBC, and JDBC query it under its AxialDB name, and one query there can join it with tables from MySQL, MongoDB, or other PostgreSQL servers.
- **Partitions and prepared transactions.** A partitioned parent is a source. `TRUNCATE` of a partition, `DROP TABLE` of a partition, and `DETACH PARTITION` take its rows out of the live table, `ATTACH PARTITION` reads the attached partition in, and a new `PARTITION OF` is followed. A prepared transaction reaches the table at `COMMIT PREPARED`, never at `ROLLBACK PREPARED`. A live create is refused while a prepared transaction holds its source table, and the message names the transaction.
- **Where the engine resumes.** The engine's position is its replication slot, one for each database with live tables, made by the first live create there. The slot keeps WAL on the server until the engine has confirmed it, so set `max_slot_wal_keep_size`: past it the slot is invalidated, and the engine makes a new one and reads the live tables of the source again (`rereading`) instead of filling the server's disk.
- **Standbys and failover.** The package goes on the primary and on every standby that can be promoted. The engine's replication slot is marked for failover; with `synchronized_standby_slots` on the primary and `sync_replication_slots = on` on each standby, a failover does not make the live tables read again.
- **Backups and upgrades.** `pg_dump` keeps working: an AxialDB table is dumped with no rows, with a warning. For `pg_upgrade`, `axialdb export-tables` before and `axialdb create-tables` after, with the library for the new major version.
