# AxialDB for PostgreSQL — Windows x64 (Postgres shim package)

This package lets a PostgreSQL server create and query AxialDB tables from inside PostgreSQL, with `CREATE TABLE ... USING axialdb AS SELECT` and ordinary `SELECT`. It is the AxialDB extension, one library for each supported major version. The tables themselves live in the **AxialDB engine**, which comes in its own package: install that first, on this machine or on another one, and give this server a `[sources.<name>]` entry there with its accounts (the engine package's guide, "Connect a PostgreSQL server").

Without this package the engine still makes tables from this server, with the `axialdb` command line; they are queried through the engine (the command line, ODBC, JDBC) and not from inside PostgreSQL. That is also the only way on a managed service (RDS, Cloud SQL, Azure), which does not load custom extensions.

The download is free; the caps of the free version (5 tables, 2 of them live) are the engine's. Read [TERMS.md](TERMS.md) before you rely on it in production.

## What is in the zip

| File | What it is |
|------|------------|
| `axialdb-pg<major>-windows-x64.dll` | The extension, one file for each major version: `17`, `18` |
| `axialdb.control`, `axialdb--1.0.sql` | The extension's definition, the same for every major version |
| `axialdb-shim.toml` | This server's settings: where the engine is, and which source this server is |
| `TERMS.md`, `THIRD-PARTY-NOTICES.md`, `VERSION` | Terms, notices, and the build |

## What you need first

- PostgreSQL **17.5** or later, or **18**, 64-bit, the EDB build for Windows (the installer or the binaries archive). 17.5 fixed a loss of data in logical decoding that nothing can detect from outside.
- The AxialDB engine installed and running, with a `[sources.<name>]` entry for this server.
- An administrator PowerShell, and a PostgreSQL superuser for `CREATE EXTENSION`.

Before you unpack the zip, clear the mark Windows puts on a file a browser downloaded: right-click the zip, Properties, tick **Unblock**, OK (or `Unblock-File .\axialdb-postgres-shim-7.0.0-windows-x64.zip`).

## Install

The package goes on the primary and on every physical standby that can be promoted: `postgresql.conf` and `ALTER SYSTEM` settings are not replicated. `CREATE EXTENSION` runs on the primary only, since the catalog replicates.

1. The extension, into the server's folders. Pick the file for the major version `SHOW server_version` reports; `$pg` is that server's installation folder:

   ```powershell
   $major = 17
   $pg = "C:\Program Files\PostgreSQL\$major"
   Copy-Item ".\axialdb-pg$major-windows-x64.dll" "$pg\lib\axialdb.dll"
   Copy-Item .\axialdb.control, .\axialdb--1.0.sql "$pg\share\extension\"
   ```

   The library must be named `axialdb.dll`. When you later move to another major version, install the file for the new version into that version's folder.

2. This server's settings:

   ```powershell
   New-Item -ItemType Directory -Force -Path C:\ProgramData\AxialDB\postgres | Out-Null
   Copy-Item .\axialdb-shim.toml C:\ProgramData\AxialDB\postgres\axialdb-shim.toml
   ```

   The file names the engine (`engine = "127.0.0.1:9742"` when it runs on this machine) and this server's source (`source = "pg"`, the name of its `[sources.<name>]` entry in the engine's config). Change either to match. The account the PostgreSQL service runs as (`NT AUTHORITY\NetworkService` for the EDB installer) must be able to read it; the folder's default rights allow that. An engine on another machine also needs a secret and usually TLS: the engine package's `remote-engine.md`.

3. Load the extension in every session, and tell it where its settings are. On each server, the standbys too:

   ```sql
   ALTER SYSTEM SET session_preload_libraries = 'axialdb';
   ALTER SYSTEM SET axialdb.config = 'C:/ProgramData/AxialDB/postgres/axialdb-shim.toml';
   SELECT pg_reload_conf();
   ```

   Write the path with forward slashes. Keep any library `session_preload_libraries` already lists, separated by a comma. No restart is needed; a session connected before this has no AxialDB hooks, so reconnect.

4. In each database that will hold AxialDB tables, on the primary:

   ```sql
   CREATE EXTENSION axialdb;
   GRANT USAGE ON SCHEMA axialdb TO axialdb;
   GRANT EXECUTE ON FUNCTION axialdb.drop_table(regclass) TO axialdb;
   ```

   `axialdb` here is the engine's main account. With the extension, every create is the statement, also from the command line, so that account needs `CREATE` on the schemas the tables go into.

The extension's schema is `axialdb`. A role of that name finds it first on the default `search_path`, whose first entry is `"$user"`, so its unqualified `CREATE TABLE` fails with `permission denied for schema axialdb`. Name the schema in the statement, or set the role's `search_path`.

## First tables

A snapshot copies the query's result once:

```sql
CREATE TABLE public.t USING axialdb AS SELECT 1 AS id, 'hello' AS msg;
SELECT * FROM public.t;
```

A live table follows its source tables. It needs the two accounts of this server's source in the engine's config (`user` and `capture_user`), `wal_level = logical`, and on each source table a primary key, `REPLICA IDENTITY FULL`, and the publication `axialdb` (`axialdb enable-live` sets these up; the engine package's guide). What its query may contain is in the engine package's `live-tables.md`.

```sql
CREATE TABLE sales.orders_lv USING axialdb WITH (live) AS
SELECT id, customer_id, created_at, total FROM sales.orders;

SELECT axialdb.cdc_status('sales.orders_lv');   -- wait for healthy
SELECT customer_id, SUM(total) FROM sales.orders_lv GROUP BY customer_id;
```

`WITH (live, schema = 'reporting')` puts the AxialDB table into another schema of the engine. `DROP TABLE sales.orders_lv` removes both the PostgreSQL table and the engine's. An AxialDB table's permissions are its own: no `GRANT` or policy of the source tables is copied or followed.

A table created here is also a table of the engine: the command line, ODBC, and JDBC query it under its AxialDB name, and one query there can join it with tables from other sources.

A `SELECT` over AxialDB tables alone runs in the engine, and the answer is the engine's; a statement that mixes AxialDB tables with others, an `INSERT ... SELECT` from one, and a view over one are refused, with the reason. **This is not the whole of Postgres's dialect:** the supported SQL is the engine's (Apache DataFusion's) and the listed translations, and a Postgres form outside them is refused, or has the engine's meaning. Run a report's statements on both tables and compare before you move it. The language, the few names the extension rewrites, and the meanings that are the engine's are in `sql-dialect.md` and `reads.md` in the engine package.

## Standbys, failover, backups, upgrades

- **A standby:** install the package and set step 3 on it, as above. A standby without the package fails only the queries that touch an AxialDB table. Reads on a standby are not promised by this release.
- **Failover:** the engine follows a switchover or a failover by itself when its source lists the servers (`hosts`, `capture_hosts`) or its one address follows the primary. `synchronized_standby_slots` on the primary, and `sync_replication_slots = on` on each standby, keep the live tables from being read again after a failover.
- **`pg_dump`** keeps working: an AxialDB table is dumped with no rows, with a warning; `--exclude-table` gives a clean dump. A restore's statements for those tables fail and everything else restores. Run `axialdb export-tables > tables.json` before any restore, and `axialdb create-tables < tables.json` after it.
- **`pg_upgrade`:** `axialdb export-tables > tables.json`, drop the AxialDB tables (which also drops the engine's slots), upgrade and install the file for the new major version, then `axialdb create-tables < tables.json`. Carry `wal_level = logical` and the engine's `pg_hba.conf` lines over to the new cluster before the creates.
- **A lost engine machine:** drop its slots, or they keep WAL:

  ```sql
  SELECT pg_drop_replication_slot(slot_name) FROM pg_replication_slots WHERE slot_name LIKE 'axialdb\_%';
  ```

## If something fails

| What you see | What it usually means |
|--------------|------------------------|
| `CREATE TABLE ... USING axialdb` says the access method does not exist | `CREATE EXTENSION axialdb` has not run in this database |
| A create says the engine cannot be reached | The engine is stopped, or `engine` in `axialdb-shim.toml` is wrong, or the session started before step 3: reconnect |
| `could not access file "$libdir/axialdb"` | The library is not in the running server's `lib` folder, or not named `axialdb.dll` |
| A live `CREATE` fails at once | The query is outside `live-tables.md`, a source table has no primary key or `REPLICA IDENTITY FULL`, or `user` or `capture_user` of this server's source is empty in the engine's config. The error says which |
| A live `CREATE` waits | The first live create in a database makes the engine's replication slot, and PostgreSQL makes one only once every transaction open on the server has ended. A session left idle in a transaction holds it |
| `permission denied for schema axialdb` | The role is named `axialdb` and its `search_path` finds the extension's schema first. Name the schema in the statement |
| The table stays `catching_up` | The engine is still applying the changes since the first copy. Queries are refused until it is `healthy` |

## Remove it

Drop the AxialDB tables first (`DROP TABLE` of each). Then, in each database that has the extension:

```sql
DROP EXTENSION axialdb;
```

and on each server:

```sql
ALTER SYSTEM RESET session_preload_libraries;   -- or set it again without axialdb
ALTER SYSTEM RESET axialdb.config;
SELECT pg_reload_conf();
```

Remove `axialdb.dll` from the server's `lib` folder, `axialdb.control` and `axialdb--1.0.sql` from `share\extension`, and `C:\ProgramData\AxialDB\postgres\axialdb-shim.toml`. If the engine is gone for good too, drop its slots with the statement above.
