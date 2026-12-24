## AxialDB 7.0.0 - MySQL shim for MySQL 9.7

| Zip | Build-ID | SHA256 |
|-----|----------|--------|
| `axialdb-mysql-shim-7.0.0-9.7-windows-x64.zip` | `20261223-003` | `64d015578e3855774609b10f433d68a9b25d492148698ec8216bdfd84048e4e2` |
| `axialdb-mysql-shim-7.0.0-9.7-linux-x64.zip` | `20261223-003` | `858af58cface20ea612483ef64cb1a19eba118dffa818bb24d2386157285acaf` |

**Released:** 2026-12-24

The AxialDB plugin for MySQL 9.7.0, 9.7.1, and 9.7.2, and its bridge: create and query AxialDB tables from inside MySQL with `CREATE TABLE ... ENGINE=AXIALDB` and ordinary `SELECT`. It needs the AxialDB engine of the same version, from the [`engine/v7.0.0`](https://github.com/AxialDB/releases/releases/tag/engine/v7.0.0) release. Free within the engine's caps: 5 tables, 2 of them live. [Terms of use](https://github.com/AxialDB/releases/blob/mysql/9.7/v7.0.0/TERMS.md).

### Install

Install the engine first, then: [Windows guide](https://github.com/AxialDB/releases/blob/mysql/9.7/v7.0.0/mysql/9.7/windows/README.md) · [Linux guide](https://github.com/AxialDB/releases/blob/mysql/9.7/v7.0.0/mysql/9.7/linux/README.md)

Requires a MySQL 9.7 server you run yourself. Managed services such as Amazon RDS and Aurora cannot load a storage-engine plugin; the engine alone still makes tables from them. The plugin file must match the patch `SELECT VERSION()` reports; the zip has one for each of 9.7.0, 9.7.1, and 9.7.2.

### What is new in 7.0.0

- **Every read of an AxialDB table runs in the engine, whole.** A `SELECT` over AxialDB tables is written in MySQL's dialect as before; MySQL's spellings of what the engine has under another name (`GROUP_CONCAT`, `DATE_FORMAT`, `IF`, `YEAR`, `CAST(x AS SIGNED)`, and the others in `sql-dialect.md`) are translated first, and the answer is the engine's. MySQL never reads the table row by row. **This is not the whole of MySQL's dialect:** a MySQL form outside the engine's SQL and the listed translations is refused, or has the engine's meaning. Run a report's statements on both tables and compare before you move it.
- **The session's time zone** holds in every read, also over several tables: `TIMESTAMP` columns, `NOW()`, `CURDATE()`, `UNIX_TIMESTAMP`, and `FROM_UNIXTIME` mean what they mean in the session's `time_zone`.
- **Prepared statements** (`PREPARE`/`EXECUTE`, and drivers that prepare on the server: Tableau's MySQL connector, Java with `useServerPrepStmts`) send their parameters to the engine, and get the answer in MySQL's binary form, each value in its column's type.
- **The changes of the engine's live tables reach tables made here too:** partitions, XA transactions, `TRUNCATE TABLE`, primary-key updates, `JSON`/`ENUM`/`SET` columns, more character sets, snowflake stars. The engine's release notes list them.
- **Failover:** with the engine's `hosts` and `capture_hosts` for this server's source, and `replicate_ddl = true`, a promoted replica's MySQL has the definitions of the AxialDB tables and reads them.
- **A live create returns as soon as its rows are received.** `SELECT axialdb_cdc_status('your_db', 'your_table');` shows when the table is `healthy` and answers queries.
- **Removing the plugin:** `FLUSH TABLES` before `UNINSTALL PLUGIN axialdb`, which MySQL refuses while it holds an AxialDB table open. No restart of MySQL is needed for it.

### Changes that refuse what 6.0.0 accepted

A statement on an AxialDB table that the engine cannot run is refused, with the reason, and MySQL does not run it instead:

- a statement that mixes an AxialDB table with an InnoDB table or a view of MySQL (the message names it);
- anything other than a `SELECT` that reads an AxialDB table: `INSERT ... SELECT`, `CREATE TABLE ... AS SELECT`, `UPDATE` or `DELETE` that read one, `SELECT ... INTO`, `SELECT ... FOR UPDATE`;
- a user or system variable (`@name`) in the statement, and a statement inside a stored routine;
- `CREATE VIEW` or `ALTER VIEW` over an AxialDB table, which already is one.

The live-table rules of the engine's release notes apply to `COMMENT='live'` creates too: joins on whole numbers or text only, and `TIMESTAMP` literals with their zone.

`mysqldump` reads an AxialDB table as any client does; restoring that dump is refused at the table. Skip these tables with `--ignore-table`, and make them again with `axialdb create-tables`.

### Upgrading from 6.0.0

The 7.0.0 engine refuses the 6.0.0 plugin, and a 7.0.0 plugin needs the 7.0.0 engine: upgrade both together, by the engine's release notes, "Upgrading from 6.0.0". On each MySQL server, after the AxialDB tables are dropped and MySQL is stopped, replace the plugin file and the bridge with this zip's; `axialdb-shim.toml` stays as it is.
