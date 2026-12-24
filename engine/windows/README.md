# AxialDB engine — Windows x64

AxialDB keeps a columnar copy of the tables your reports use and answers the heavy queries from that copy. One engine reads MySQL servers, PostgreSQL servers, and MongoDB replica sets, on the same machine or on others, and one query can join tables from several of them. Your databases stay the system of record; AxialDB does not write to them.

This package is the engine: the server process, the `axialdb` command line, and the ODBC and JDBC drivers for reporting tools. It is all you need to make tables from MySQL, PostgreSQL, and MongoDB and to query them. To create and query AxialDB tables from inside MySQL or PostgreSQL as well, add the **MySQL shim package** or the **Postgres shim package** to that server; its guide says how.

The download is free for **5 tables**, **2 of them live**. It does not expire. Read [TERMS.md](TERMS.md) before you rely on it in production: the free version is provided as-is, with no support agreement. A license file on this same engine raises the caps and is how support is agreed. Contact info@axialdb.com.

## What is in the zip

| File | What it is |
|------|------------|
| `axialdb-engine.exe` | The engine |
| `axialdb.exe` | The command line |
| `axialdb.toml` | The engine's config |
| `odbc\` | The ODBC driver, its install script, the Tableau customization file with its install script, and the driver's guide (`odbc\README.md`): Tableau, Power BI, Excel, and other ODBC programs |
| `jdbc\` | The JDBC driver and its guide (`jdbc\README.md`): DBeaver and other Java programs |
| `live-tables.md` | What a live table can be, for MySQL, PostgreSQL, and MongoDB |
| `sql-dialect.md` | The SQL the engine runs, and what the ODBC and JDBC drivers and the MySQL and Postgres shims translate |
| `reads.md` | What a read of AxialDB tables runs on, what is refused, and the meanings that are the engine's |
| `remote-engine.md` | The engine on a machine of its own, with secrets and TLS |
| `TERMS.md`, `THIRD-PARTY-NOTICES.md`, `VERSION` | Terms, notices, and the build |

## What you need first

- Windows x64 and an administrator PowerShell for the install.
- A source: MySQL **9.7**, PostgreSQL **17.5** or newer (18 too), or MongoDB **8.0** or newer as a replica set. What each needs for live tables is under "Connect a MySQL server", "Connect a PostgreSQL server", and "Connect a MongoDB replica set" below.

## Where the files go

These paths match the `axialdb.toml` in the zip. If you move anything, change the config to match.

| What | Path |
|------|------|
| Engine and command line | `C:\Program Files\AxialDB\` |
| Config | `C:\ProgramData\AxialDB\mysql\axialdb.toml` |
| Columnar data and catalog | `C:\ProgramData\AxialDB\mysql\data\` |
| Log | `C:\ProgramData\AxialDB\mysql\logs\axialdb-engine.log` |
| Service | `AxialDBEngine`, as LocalSystem |

## Install

Administrator PowerShell, in the folder of the unpacked zip.

Before you unpack it, clear the mark Windows puts on a file a browser downloaded: right-click the zip, Properties, tick **Unblock**, OK (or `Unblock-File .\axialdb-engine-7.0.0-windows-x64.zip`). With the mark still on, PowerShell refuses the scripts in `odbc\` as not signed.

1. The engine and the command line, and the command line on the `PATH`:

   ```powershell
   New-Item -ItemType Directory -Force -Path "C:\Program Files\AxialDB" | Out-Null
   Copy-Item .\axialdb-engine.exe, .\axialdb.exe "C:\Program Files\AxialDB\"
   $path = [Environment]::GetEnvironmentVariable("Path", "Machine")
   if ($path -notlike "*C:\Program Files\AxialDB*") {
     [Environment]::SetEnvironmentVariable("Path", "$path;C:\Program Files\AxialDB", "Machine")
   }
   ```

2. The config and the folders. The `icacls` line keeps the database passwords, once you add them, readable only by SYSTEM and administrators.

   ```powershell
   New-Item -ItemType Directory -Force -Path `
     C:\ProgramData\AxialDB\mysql\data, `
     C:\ProgramData\AxialDB\mysql\logs | Out-Null
   Copy-Item .\axialdb.toml C:\ProgramData\AxialDB\mysql\axialdb.toml
   icacls C:\ProgramData\AxialDB\mysql\axialdb.toml /inheritance:r /grant:r "SYSTEM:(F)" "Administrators:(F)"
   ```

3. The service:

   ```powershell
   $config = "C:\ProgramData\AxialDB\mysql\axialdb.toml"
   $engine = "C:\Program Files\AxialDB\axialdb-engine.exe"
   New-Service -Name AxialDBEngine -BinaryPathName "`"$engine`" --config `"$config`"" `
     -DisplayName "AxialDB engine" -StartupType Automatic
   sc.exe failure AxialDBEngine reset= 86400 actions= restart/60000/restart/60000/restart/60000
   Start-Service AxialDBEngine
   Get-Service AxialDBEngine
   ```

4. Check it, in a new PowerShell window (it reads the new `PATH`):

   ```powershell
   axialdb sources
   ```

   It lists the sources of the config with the state of each. The shipped config has one MySQL source, `mysql`, on `127.0.0.1:3306`, with no accounts yet.

   Right after a start the engine needs a few seconds before it answers, longer with many tables: it opens its catalog and starts capture first. Until then `axialdb` says `cannot reach the engine at 127.0.0.1:9742`; run it again. A script that starts the engine should wait for `axialdb sources` to answer before it goes on.

The engine listens on `127.0.0.1:9742`: only programs on this machine reach it. To serve database servers with a shim, and reporting tools, on other machines, see [remote-engine.md](remote-engine.md).

## Connect a MySQL server

Each MySQL server is one `[sources.<name>]` entry in `C:\ProgramData\AxialDB\mysql\axialdb.toml`. The shipped entry is `[sources.mysql]`; give a second server an entry of its own with another name. Set `host` and `port` to where the engine reaches the server.

The engine uses two MySQL accounts, and neither stands in for the other:

- `user` is the engine's own account. With it the engine reads the columns and keys of the source tables and the server's position when a live table is created, and it copies the rows of a table the command line creates on a server without the AxialDB plugin.
- `capture_user` reads the binlog, for live tables.

```sql
CREATE USER 'axialdb'@'127.0.0.1' IDENTIFIED BY 'choose-a-password';
GRANT SELECT, SHOW VIEW ON *.* TO 'axialdb'@'127.0.0.1';
CREATE USER 'axialdb_cdc'@'127.0.0.1' IDENTIFIED BY 'choose-another-password';
GRANT REPLICATION SLAVE, REPLICATION CLIENT, SELECT ON *.* TO 'axialdb_cdc'@'127.0.0.1';
```

Write the engine's address in place of `127.0.0.1` when the engine runs on another machine. `SELECT` for `axialdb` may be narrowed to the databases your tables read. On a server with the AxialDB plugin, the command line's creates and drops run as statements on that server, so there `axialdb` also needs `CREATE`, `DROP`, and `INSERT`.

For **live** tables the server writes a row-based binlog with GTIDs:

```sql
SELECT @@binlog_format, @@binlog_row_image, @@binlog_row_metadata, @@gtid_mode;
-- expect: ROW, FULL, FULL, ON
```

Changing those on a server in production is a replication change. Plan it.

In the config, under the source, set `user = "axialdb"`, `password`, `capture_user = "axialdb_cdc"`, and `capture_password`, then `Restart-Service AxialDBEngine`. To read the binlog from a replica, add `capture_host` and `capture_port`. `axialdb sources` shows `ok` for the capture once it is connected, or the reason it is not.

## Connect a PostgreSQL server

Uncomment the `[sources.pg]` entry at the end of the config, or give each server an entry of its own with another name. `database` is the database a table name without one means.

The engine uses two PostgreSQL accounts, kept apart so that the account that reads tables cannot stream the WAL:

```sql
-- The main account: creates, the first copy, the catalog check.
CREATE ROLE axialdb LOGIN PASSWORD 'choose-a-password';
GRANT CONNECT ON DATABASE shop TO axialdb;
GRANT SELECT ON sales.orders, sales.customers TO axialdb;

-- The capture account: the stream, and the engine's slots. No SELECT on the tables.
CREATE ROLE axialdb_cdc LOGIN REPLICATION PASSWORD 'choose-another-password';
GRANT CONNECT ON DATABASE shop TO axialdb_cdc;
```

Both connect through an ordinary `host` line of `pg_hba.conf` with `scram-sha-256`: a logical replication connection does not match the `replication` keyword.

For **live** tables the server needs logical decoding, and a limit on the WAL a slot may keep:

```sql
ALTER SYSTEM SET wal_level = logical;      -- a restart
ALTER SYSTEM SET max_slot_wal_keep_size = '50GB';
```

A replication slot keeps WAL on the server until the engine has confirmed it, so an engine that is down for a weekend can fill the server's disk without the limit. The database needs a real encoding, such as `UTF8`: a database in `SQL_ASCII` is refused for live tables. Each watched table needs a primary key, `REPLICA IDENTITY FULL`, and membership in the publication `axialdb`; `axialdb enable-live --source pg --schema shop.sales` makes those settings when its account has the right, and prints the statements when it has not.

In the config, under the source, set `user`, `password`, `capture_user`, and `capture_password`, then `Restart-Service AxialDBEngine`. `axialdb sources` shows `ok` for the capture once it is connected, or the reason it is not. The first live create in a database makes the engine's replication slot, and PostgreSQL makes one only once every transaction open on the server has ended: a session left idle in a transaction makes that create wait. Standbys, failover, `pg_dump`, `pg_upgrade`, and managed services are in the Postgres shim package's guide; what they say about the engine holds without the extension too.

## Connect a MongoDB replica set

Uncomment the `[sources.mongo]` entry at the end of the config and write your replica set's URI with an account that has the `read` role on the databases your tables read. One member is enough; a standalone server has no change stream, and sharded clusters are not supported.

For **live** tables, enable post-images once on each source collection (a DBA's task; the engine's account does not need the right):

```javascript
db.runCommand({ collMod: "customers", changeStreamPreAndPostImages: { enabled: true } })
```

Then `Restart-Service AxialDBEngine`.

## First tables

A **snapshot** copies a query's result once. A **live** table follows its source; what its query may contain is in [live-tables.md](live-tables.md).

```powershell
# MySQL: the name is the MySQL database and table, as on that server.
axialdb create-table shop.orders_snap --source mysql `
  --query "SELECT o.id, o.created_at, c.country, o.total FROM shop.orders o JOIN shop.customers c ON c.id = o.customer_id"
axialdb create-table shop.orders_live --source mysql --mode live `
  --query "SELECT id, customer_id, created_at, total FROM shop.orders"

# PostgreSQL: the name is the database, schema, and table; the table lands in shop_sales.
axialdb create-table shop.sales.invoices_live --source pg --mode live `
  --query "SELECT id, customer_id, issued_at, amount FROM sales.invoices"

# MongoDB: the name is the AxialDB table; FROM names the Mongo database and collection.
axialdb create-table crm.customers --source mongo --mode live `
  --query "SELECT _id, CAST(customer_id AS BIGINT) AS customer_id, address.state AS state FROM crm.customers"

axialdb tables
axialdb query "SELECT schema_name, table_name, status FROM axialdb.tables"
axialdb query "SELECT c.state, SUM(o.total) AS total FROM shop.orders_live o JOIN crm.customers c ON c.customer_id = o.customer_id GROUP BY c.state"
```

A live table answers queries once its status is `healthy`. On a MySQL server with the AxialDB plugin, or a PostgreSQL server with the AxialDB extension, the same table also appears in that server, and can be queried there.

`axialdb drop-table shop.orders_snap` removes a table. `axialdb --help` lists every command.

## Reporting tools

What SQL each tool may write, and what the drivers translate, is in [sql-dialect.md](sql-dialect.md).

- **ODBC** (Tableau, Power BI, Excel): register the driver with `.\odbc\register-axialdb-odbc.ps1` from an administrator PowerShell, then connect with `Driver={AxialDB};Server=127.0.0.1;Port=9742;DbIdentity=<schema>;`. For Tableau Desktop also run `.\odbc\install-tableau-tdc.ps1` and restart Tableau. Details in `odbc\README.md`.
- **JDBC** (DBeaver): `jdbc\axialdb-jdbc.jar` with `jdbc\axialdb_jdbc.dll` beside it, URL `jdbc:axialdb://127.0.0.1:9742`. Details in `jdbc\README.md`.

## Keep the table definitions

```powershell
axialdb export-tables > tables.json
```

writes every table's definition. After a source server is replaced, or on a new engine machine, `Get-Content tables.json | axialdb create-tables` creates them again under the same names. Keep the file off the engine's machine, for example from a nightly task.

**Write the database in the query.** On MySQL, a table made with `USE shop; … FROM orders` is written to the file as `FROM orders`, and `create-tables` fails for it with "No database selected"; `FROM shop.orders` works. The other tables in the file are still created, and the command names the ones that failed. On Mongo the query's `FROM` always names the database. A table made from a session's temporary table cannot be made again.

## Tables nobody reads

A table stays until you drop it. To have the engine remove unused tables by itself, set `unused_days` under `[retention]` in the config to a smaller number and restart the engine: a table that no query has read for that many days is then deleted, a live one too, and the engine's log names it. The shipped value, 36500, is a hundred years. Do not set 0: it deletes every table at the next check.

## Free version and license

A sixth table, or a third live table, is refused; existing tables stay. Place `axialdb.lic` beside `C:\ProgramData\AxialDB\mysql\axialdb.toml` and `Restart-Service AxialDBEngine` to raise the caps.

## Upgrading from 6.0.0

The 7.0.0 engine refuses the 6.0.0 MySQL plugin, so upgrade the engine and the MySQL shim together. The 6.0.0 config is read as it is; the new keys (the folding keys under `[engine]`, a `[sources.<name>]` entry for PostgreSQL) are optional.

1. With 6.0.0 still running, save the table definitions: `axialdb export-tables > tables.json`.
2. Check the live queries in the file. 7.0.0 refuses a live join on anything but two whole numbers or two text columns, and a literal compared with a `TIMESTAMP` column without its zone (`'2026-01-31 14:00:00+05:00'`). Change such a query in the file.
3. Drop every AxialDB table: in MySQL, `DROP TABLE` of each; for the others, `axialdb drop-table`.
4. Stop MySQL and `AxialDBEngine`. Copy `axialdb-engine.exe` and `axialdb.exe` of this zip over the old ones in `C:\Program Files\AxialDB\`. Keep `C:\ProgramData\AxialDB\mysql\axialdb.toml`, and in it set `unused_days = 36500` under `[retention]`: the 6.0.0 config has 30, and the engine deletes a table that no query has read for that many days. On each MySQL server with the plugin, install the MySQL shim package of 7.0.0 by its guide. Replace the ODBC and JDBC drivers with the ones in this zip, by their guides.
5. Start `AxialDBEngine`, then MySQL, and `axialdb create-tables < tables.json`.

## If something fails

| What you see | What it usually means |
|--------------|------------------------|
| `axialdb` is not recognized | The PowerShell window was opened before the `PATH` changed. Open a new one |
| `cannot reach the engine at 127.0.0.1:9742` | AxialDBEngine is stopped, or started moments ago and not answering yet (run it again). `Get-Service AxialDBEngine`, and the log below |
| A live create fails at once | The query is outside [live-tables.md](live-tables.md), or `user` or `capture_user` of the source is empty. The error says which |
| Status `opening` after a start | The engine has not opened the table yet; it opens them one at a time, the smallest first. A query on it opens it and answers, slower by that open |
| Status stays `catching_up` | The engine is still applying the source's changes since the first copy. Queries are refused until it is `healthy` |
| The engine takes minutes to start | It was not stopped by `Stop-Service` (a crash, End task, a power loss): the start repairs the index file of each table written since its last clean stop, once, minutes for a large table. The log line `cdc start-up: every live table is open` says when it is done |
| `register-axialdb-odbc.ps1 ... is not digitally signed` | The zip was unpacked with its internet mark still on it. `Unblock-File .\odbc\*.ps1` and run it again, or `powershell -ExecutionPolicy Bypass -File .\odbc\register-axialdb-odbc.ps1` |

Engine log: `C:\ProgramData\AxialDB\mysql\logs\axialdb-engine.log`.

## Remove it

Drop the AxialDB tables first, with `axialdb drop-table` or `DROP TABLE` inside MySQL or PostgreSQL. On PostgreSQL that also drops the engine's replication slots; a slot left behind keeps WAL on the server, and the Postgres shim package's guide shows how to drop it.

```powershell
Stop-Service AxialDBEngine
sc.exe delete AxialDBEngine
Remove-Item -Recurse "C:\Program Files\AxialDB"
.\odbc\register-axialdb-odbc.ps1 -Remove
```

Then take `C:\Program Files\AxialDB` out of the Machine `PATH`. Deleting `C:\ProgramData\AxialDB\mysql` deletes the config and the columnar copies.
