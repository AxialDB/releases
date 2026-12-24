# Live tables: what they can be

A **snapshot** table is a copy of a query's result, made once. Any query its source can run is fine, and the table is refreshed by creating it again.

A **live** table follows its source: inserts, updates, and deletes reach it on their own, usually within a few seconds. AxialDB reads the MySQL binlog, PostgreSQL's logical replication stream, or the MongoDB change stream itself; you run nothing else. In exchange, the query that defines a live table is restricted to what AxialDB can keep correct change by change. A live create outside the rules below **fails**, with a message that names the rule. It never falls back to a snapshot without saying so.

A create whose source stops answering while it reads (the connection times out or is closed) **fails**, and the message ends "run the create again". Nothing of it is kept, and the engine does not run the copy again by itself.

AxialDB tables are **read-only**. Changes come from the source tables and collections. [What a read runs on, and what it means there.](reads.md)

The free version allows **5 tables**, **2 of them live**, from all sources together. A sixth table, or a third live table, is refused; existing tables stay. A license file beside the engine's `axialdb.toml` raises the caps after a restart of the engine. Contact info@axialdb.com. Use is as-is; see `TERMS.md`.

## Status

A new live table answers no query until it has caught up with its source. Then its status is `healthy`:

```bash
axialdb query "SELECT schema_name, table_name, status FROM axialdb.tables"
```

From inside MySQL: `SELECT axialdb_cdc_status('your_db', 'your_table');`

| Status | Meaning |
|--------|---------|
| `healthy` | Following its source. |
| `opening` | The engine has not opened the table since it started. A query opens it, then answers from its latest data; it is slower by that open. |
| `catching_up N%` | Reading the changes made since its first copy; N is how far it is. Queries are refused until it is `healthy`. A create returns as soon as its rows are received, with the table in this status, from the command line and inside MySQL or PostgreSQL alike, so the session is free for other work; poll the status before reading the table. A read before then is refused at once, with the same words from every client and host: `AxialDB CDC fail-closed until healthy (status catching_up 40%)`. In Postgres a read of the table inside the transaction that creates it is refused too, with `AxialDB CDC fail-closed until healthy (create in progress)`, and like any error it ends the transaction, the create with it: commit the create first. On a large table this takes minutes: the engine builds the table from its copy after the create returns. |
| `updating N% of a change of R rows` | A large change to its source (10,000 rows or more) is being applied, or waits for its turn. Queries still answer, from the table as it was before the change; the change shows all at once when it is applied. For a star whose change goes through the copies of its tables first, the copies take the first half of the percentage. |
| `updating (receiving a change: R rows so far)` | A large transaction on its source is still arriving. Queries answer as above. |
| `stale since <time>` | Its source cannot be reached. The table still answers, from the last data it received, and returns to `healthy` by itself. |
| `rereading`, with the reason | The engine reads the table again from its source: after a partition statement that moves every row, or when the source no longer has the changes the engine needs. Queries answer, from the table as it was; the new copy shows all at once. |
| `rescanning`, with the reason | The engine reads the table again after a failover in which the new main server lacks changes the table may hold. Queries are refused until the read ends. |
| `failed: <reason>. Drop it and create it again.` | It stopped following its source, and the reason says why. The table is lost: it cannot come back by itself, and a new create is the only way back. A read is refused with the same words from every client and host: `AxialDB CDC fail-closed: table shop.order_lines_live failed (<reason>). Drop it and create it again.` |
| `failed: source '<name>' is not in the engine config` | The engine's config no longer lists the table's source. The table is not lost: it still answers, from the last data it received, and follows its source again by itself once the source is back in the config. Do not drop it. |

**Drop and create only when a table is lost.** A status says "Drop it and create it again." only when the table cannot recover. Every other status, `stale since`, `rereading`, `rescanning`, `catching_up` and the source missing from the config among them, recovers by itself; dropping such a table throws it away and copies every row again.

After the engine starts, it opens its live tables one at a time, the smallest first: seconds after a clean stop, longer for a large table after a crash. Until a table is opened its status is `opening`. A query on it opens it first, then answers from its latest data: it is slower by that time, and never answers older data. A table that cannot be opened says `failed: it could not be opened: <reason>`; drop it and create it again.

A live table keeps the rows a change replaced beside its base and folds them in later. Two columns of `axialdb.tables` show where it stands:

| Column | Meaning |
|--------|---------|
| `unfolded_pct` | How much of the fold rule the table has used: 100 when the rows its changes hide reach 1% of the table, or its changed rows 10% of its size. By that point reads are about 25-30% slower than with nothing to fold (measured on a 30 million row table). |
| `last_fold` | When it last folded (UTC), empty if it never did. |

A table past the limit is folded by the engine's passes: once it has had no change for a minute (a burst under the limit too, if it reached a tenth of it; less waits for more changes), and at the latest by the hourly pass. Right after a change is applied it is folded only when it is far past the limit: three times it (`unfolded_pct` 300), changed rows of 64 MB, or one change of at least 1,000,000 rows past the limit by itself. A fold right after a change costs the change's apply that time, and saves only on a table read hundreds of times a minute (measured 2026-11-17). A fold rewrites the table's files, and changes wait while it runs; queries answer throughout. The settings are `live_fold_hidden_pct` (1), `live_fold_idle_secs` (60), `live_fold_ceiling` (3) and `live_fold_after_apply_min_rows` (1000000) in `[engine]`.

---

## MySQL

A live MySQL table is made by `CREATE TABLE ... ENGINE=AXIALDB COMMENT='live' AS SELECT ...` in a MySQL server with the AxialDB plugin, or by `axialdb create-table <db>.<table> --source <name> --mode live --query "SELECT ..."` on any MySQL server. The engine checks the query the same way, whichever way it arrives.

**What the server needs:** `binlog_format=ROW`, `binlog_row_image=FULL`, `binlog_row_metadata=FULL`, `gtid_mode=ON`. **What the engine needs**, under the source's `[sources.<name>]` in its `axialdb.toml`: `user`, its own account, which reads the source tables' columns and keys (`SELECT`, and `SHOW VIEW` for views); and `capture_user`, which reads the binlog (`REPLICATION SLAVE`, `REPLICATION CLIENT`, `SELECT`). Neither account stands in for the other. The install guide has the statements.

**The first live table of a server** may stay `catching_up` for a few minutes, also a small one: the engine starts reading the binlog, and MySQL first goes through its current binary log file to find the place. How long depends on the file's size and the disk. To start with a new, empty file, run `FLUSH BINARY LOGS` on the server the binlog is read from, before the create.

### The query

| Allowed | Refused |
|---------|---------|
| One table, or a **star**: a fact table joined to dimension tables, `F LEFT JOIN D*` or `F JOIN D*`. A dimension may hang from another dimension (a **snowflake**: an employee's department, its location, the location's region), at any depth, and a table may be joined at more than one place | A self-join, a join inside parentheses on the right side of another join, `UNION`, no `FROM`, a temporary table |
| Joins on `parent.fk = D.pk` only, the dimension's **PRIMARY KEY**, its parent the fact table or a dimension joined before it. An inner join keeps the fact rows that have their dimension row, at any level | A join on a UNIQUE index or another column, a non-equal join, a further condition in the `ON` of a `LEFT JOIN` (put the filter in the `WHERE`), a dimension tied to two tables (a loop), a dimension tied to a table joined after it |
| Source columns, renamed or not, except the fact table's key columns | Expressions, functions, casts, `CASE` |
| `WHERE` with `AND`, `OR`, `NOT`, a column against a literal (`= <> < <= > >=`), `IS [NOT] NULL`, `[NOT] IN (literals)` | A comparison of two columns, `GROUP BY`, `HAVING`, `DISTINCT`, windows, `LIKE`, `REGEXP`, subqueries in `WHERE`, functions |
| A view, a subquery in `FROM`, or a `WITH` name that is itself a plain select of columns, with or without a `WHERE`. It is read through to its tables, as MySQL does | One with `GROUP BY`, `DISTINCT`, `LIMIT`, or `UNION`; `WITH RECURSIVE`; one with a `WHERE` as the right side of a `LEFT JOIN`; one that reads several tables, joined as a dimension |
| `ORDER BY` columns of the select list, with `LIMIT` (below) | `ORDER BY` an expression, or a column that is not in the select list; `FETCH` |
| At most **100** columns | More |

**Totals and groups belong in the queries you run on the live table**, not in its definition. Make the grain live (a fact table and its dimensions) and `GROUP BY` when you query it, or make the aggregate a snapshot.

**`ORDER BY` with `LIMIT`** keeps the table to the current top N: `SELECT id, total FROM orders ORDER BY total DESC LIMIT 10` always shows the ten largest orders, as the query would. The table stores every row its `WHERE` lets through and applies the order and the limit when it is read, so a query's own `WHERE` on it applies to those N rows. The ordering columns are columns of the select list (by name, or by position as in `ORDER BY 2`), of the types allowed in `WHERE`. `LIMIT offset, count` and `LIMIT count OFFSET offset` both work. NULLs come first in ascending order and last in descending order, as in MySQL. The engine makes the first copy of such a table itself, with the source's `user` account.

### Keys

- Every source table needs a **PRIMARY KEY**. Every key column of the fact table (the one table, or the first table of a star) is in the `SELECT` under its own name, written exactly as the table declares it: `id AS order_id` is refused, and so is `SELECT ID` for a column `id` (write `id`, or `ID AS id`). Every other column may be renamed.
- The fact column a join is made on is in the `SELECT`, under any name. A dimension's key column may be left out or renamed.
- An `UPDATE` that changes a primary key on a source table is followed: the row is in the table under its new key only.

### Types

- Allowed in `WHERE`: whole numbers, `BOOLEAN`, `DATE`, `DATETIME`, `TIMESTAMP`, `DECIMAL`, `FLOAT`, `DOUBLE`, and `VARCHAR` or `TEXT` with collation **`utf8mb4_0900_bin`**.
- Allowed in a join: two whole numbers, or two `VARCHAR` or `TEXT` columns with that collation. A join on another type (`DATE`, `DATETIME`, `TIMESTAMP`, `DECIMAL`, `DOUBLE`, `BOOLEAN`), or of a whole number with text, is refused.
- A number in `WHERE` has no exponent (`0.5`, not `5e-1`). A literal compared with a `TIMESTAMP` column carries its zone (`'2026-01-31 14:00:00+05:00'`); a date alone or a time with no zone is refused. A table outlives the session that made it. `DATETIME` and `DATE` have no zone, and their literals none.
- `CHAR` and `TIME` may be selected and not used in `WHERE`. A `TIME` column is text in AxialDB.
- `JSON`, `ENUM`, and `SET` may be selected, and not used in a filter, a join, or an order. They are text in AxialDB: the JSON text, an `ENUM`'s label, a `SET`'s labels joined by commas.
- A selected text column is in a character set the engine converts exactly: `utf8mb4`, `utf8mb3`, `ascii`, `latin1`, `latin2`, `latin7`, `cp1250`, `cp1251`, `cp1256`, `cp1257`, `koi8r`, `macroman`, `cp932`, `euckr`, `gbk`. A column in another character set is refused in a live table; it works in a snapshot.
- Refused in a live table: binary columns, `BIT`, spatial types, and collations that pad with spaces (`utf8mb4_bin` among them) on a join or filter column.
- A MyISAM source table is accepted. Its first copy holds a read lock on the table and is not one snapshot with the other tables; the changes that follow make up for that. A MEMORY source table is accepted too; MySQL empties it when the server restarts.

### Changes on the source

| On the source table | The live table |
|---------------------|----------------|
| `INSERT`, `UPDATE`, `DELETE` | Applied |
| `REPLACE`, `LOAD DATA`, `ON DUPLICATE KEY UPDATE` | Applied as the inserts, updates, and deletes MySQL logs for them |
| `TRUNCATE TABLE` | Applied: the live table empties and stays `healthy` |
| `DROP TABLE`, `RENAME TABLE`, `DROP DATABASE` | Stops: `failed`, naming the statement. Drop it and create it again |
| `ALTER TABLE` that drops or changes a column the table uses, or changes the primary key | Stops the same way |
| `ALTER TABLE` that adds a column, changes an index, or touches a column the table does not use | No effect |
| `ALTER TABLE ... DROP PARTITION`, `TRUNCATE PARTITION` | Applied: that partition's rows leave the live table, which stays `healthy` |
| `ADD PARTITION` on a RANGE or LIST table | No effect |
| `EXCHANGE PARTITION`, `REORGANIZE PARTITION` | The engine reads the partitions that received rows again. The table answers as it was, a little behind, and then shows the result all at once |
| `COALESCE PARTITION`, `ADD PARTITION` on a HASH or KEY table, `PARTITION BY`, `REMOVE PARTITIONING` | Every row moves, so the engine reads the whole table again. The table answers as it was meanwhile (`rereading`) |
| `CREATE OR REPLACE VIEW`, `ALTER VIEW`, or `DROP VIEW` on a view the table was made from | No effect. The view's definition is read through at create and kept: the table goes on with the old definition. To follow a new one, drop the table and create it again. A statement on the view's tables applies as above |

**Partitions.** A customer who drops the oldest partition on a schedule keeps the live table: it is not created again. A live table over a partitioned source table records the partition each row is in, in a column of the engine's own that no query sees; a create whose columns include the name `_axialdb_partition` is refused. A table over a source that is not partitioned records nothing more. A star follows these statements on its fact table and on its dimensions, with one exception: a statement of the last row of the table above on a table the star reads through a shared copy (a dimension, and for some joins the fact table) stops the star, and its status says why. When the engine cannot apply a partition statement, or cannot read a table again, in three tries, the table stops with the cause and says to drop it and create it again; a try while the source cannot be reached is not counted. A partition statement that runs while a live create copies the table makes the create copy again, or, with the plugin, fail with `another statement is changing a table this create reads; run the create again`.

**XA transactions.** The rows of an XA transaction reach the live table when it commits, at `XA COMMIT`, and never for an `XA ROLLBACK`. A live create made while an XA transaction is prepared on the source is not refused: the new table stays `catching_up` until that transaction ends, and its status names the transaction it waits for.

**A view over an AxialDB table is refused** (`CREATE VIEW`, `ALTER VIEW`): the table already is one. Create the table again with another query, or use a query. A view over a source table, as in the table above, is not affected.

**When capture reads a replica that has stopped replicating,** `axialdb sources` says so, with the replica's last error. The live tables wait for it and do not fail.

### Several servers and failover

A source may name every server of a replication group, so that the engine follows a switchover or a failover by itself. Under the source's `[sources.<name>]`:

```toml
hosts = ["db-a:3306", "db-b:3306", "db-c:3306"]   # in place of host and port
capture_hosts = ["db-c:3306", "db-b:3306"]        # in place of capture_host and capture_port
replicate_ddl = true                               # off by default
```

- **`hosts`** lists the servers that can be the main instance. The engine's own connection, for creates, drops, and its reads of the source tables, goes to the server that takes writes (`read_only` and `super_read_only` both off). It stays there while that server answers and takes writes, and chooses again when it does not. A source gives `hosts`, or `host` and `port`, not both. One address still works where your own tooling moves a virtual IP or a DNS name.
- **`capture_hosts`** lists the servers the binlog may be read from. A server may be in both lists. With no capture address, capture reads the main instance. Capture stays on its server while that server can serve it, and then moves to a listed server that still has the binary logs the engine needs. It does not move back by itself.
- **After a switchover,** or a failover in which nothing was lost, capture goes on from the new main instance at the same GTID position. Nothing is copied again.
- **After a failover in which the new main instance lacks transactions the engine had applied,** every live table over one table of that source is read again from the new main instance, and refuses queries until the read ends (`rescanning`, with the reason): it may hold rows the new main instance never had. A star stops, and its status says to drop it and create it again.
- **When no listed server still has the binary logs the engine needs,** every live table over one table is read again and answers as it was meanwhile (`rereading`); a star stops. While a server that might have them does not answer, capture waits, and `axialdb sources` says why.
- **Two servers that take writes:** the engine does not choose between them. Capture, creates, and drops for the source wait, `axialdb sources` names both servers, and the tables that exist keep answering. It resumes by itself when only one of them takes writes.
- **A capture server that holds transactions the main instance does not have** is not read. When no capture server can be read, the tables stop, and the message names the servers and says to rebuild those replicas or list another capture server.
- **`axialdb sources`** names the server the engine is on, for the main connection and for capture.

**`replicate_ddl = true`** puts the definitions of the source's AxialDB tables into the binlog, so that the replicas have them and a promoted replica's MySQL reads its AxialDB tables. The engine writes them itself, with no rows, for every table of the source made through MySQL, live or snapshot, also those made before the setting was turned on: at its start and every minute as `CREATE TABLE IF NOT EXISTS ... ENGINE=AXIALDB`, and as `DROP TABLE IF EXISTS` a few seconds after a drop. A table with no MySQL definition (made by the CLI or the SDK) has nothing to replicate. Before you turn it on, install the plugin on every replica, with its settings file naming the engine and the same source. The plugin of a server at one of the source's addresses is accepted as that source. Without the setting a replica has no AxialDB tables and needs no plugin.

---

## PostgreSQL

A live PostgreSQL table is made with `axialdb create-table [<database>.]<schema>.<table> --source <name> --mode live --query "SELECT ..."`, or, on a server with the AxialDB extension, by `CREATE TABLE ... USING axialdb WITH (live) AS SELECT ...`. The extension is optional. Accounts and server settings are in this package's install guide, "Connect a PostgreSQL server"; the extension, standbys, and backups are in the Postgres shim package's guide.

**What the server needs:** PostgreSQL **17.5 or newer** (18 is supported) with `wal_level = logical`. Each source table has a primary key, `REPLICA IDENTITY FULL`, and is in the source's publication (`axialdb` unless the source names another); `axialdb enable-live` makes these settings when its account may, and prints the statements when it may not. **What the engine needs**, under the source's `[sources.<name>]`: `user`, the main account, with `SELECT` on the source tables, and `capture_user`, an account with `REPLICATION` for the stream and the engine's replication slots. Neither stands in for the other. A replication slot keeps WAL on the primary until the engine has confirmed it, so set `max_slot_wal_keep_size`; the install guide says what it does.

### The query

The same subset as on MySQL, above: one table or a star, plain columns, and a `WHERE` of columns against literals.

- A literal compared with a `timestamptz` column carries its zone: `'2026-01-01 00:00:00+05:00'`.
- A create typed in psql runs under `READ COMMITTED` only.
- A live create is refused for a role that row security applies to on a source table.

### Keys

Every source table needs a **primary key**. The rules for the key columns in the `SELECT` are those of the MySQL section.

### Types

- Whole numbers, `boolean`, `numeric(p,s)` up to 38 digits, `date`, `timestamp`, `timestamptz`, `text`, `varchar`, and a domain over one of them may be selected and filtered. `real` and `double precision` may be used in `WHERE`, not in a join.
- Select-only, as text, with no filter, join, or `ORDER BY` on the column: `char(n)`, `uuid`, `json`, `jsonb`, enums, arrays, `time`, `timetz`, `interval`.
- Left out of a live table: `numeric` with no size or above 38 digits, `bytea`, `bit`, `money`, `oid`, `xml`, `inet`, ranges, and every other type. A live query has no casts; cast such a column in a snapshot.
- A database in `SQL_ASCII` is refused for a live table.
- A nondeterministic collation is refused on a join, filter, or ordering column. `<`, `<=`, `>`, `>=`, and `ORDER BY` on text need a bytewise collation: `C`, `POSIX`, `C.UTF-8`, or `ucs_basic`.

### Changes on the source

| On the source table | The live table |
|---------------------|----------------|
| `INSERT`, `UPDATE`, `DELETE` | Applied |
| `TRUNCATE` of the table, or of one partition | Applied: those rows leave the live table, which stays `healthy` |
| `DROP TABLE` of a partition, `DETACH PARTITION` | Applied: that partition's rows leave the live table, which stays `healthy` |
| `ATTACH PARTITION` | The engine reads the attached partition, and its rows enter the live table |
| `CREATE TABLE ... PARTITION OF` the source table | No effect: the new partition is followed. It needs `REPLICA IDENTITY FULL` once it takes updates or deletes |
| `DROP TABLE`, `ALTER TABLE ... RENAME TO`, `SET SCHEMA`, `DROP SCHEMA ... CASCADE`, `DROP DATABASE` | Stops: `failed`, and the status names the change. Drop it and create it again |
| `ALTER TABLE` that drops, renames, or changes the type of a column the table uses, or changes or drops the primary key; `REPLICA IDENTITY` set to anything but `FULL`; the table taken out of the publication; `SET UNLOGGED` | Stops the same way |
| `ADD COLUMN`; a change to a column the table does not use; indexes, constraints other than the primary key, defaults, `GRANT`, `COMMENT` | No effect |

**Partitions.** A partitioned parent is a source, and a customer who drops or detaches the oldest partition on a schedule keeps the live table: it is not created again. This works with and without the extension. Without the extension the engine finds a drop, a detach, or an attach of a partition by a check of the catalog, within 30 seconds. A star follows these statements on its fact table and on its dimensions. As on MySQL, a create whose columns include the name `_axialdb_partition` is refused.

**Two-phase transactions.** The rows of a transaction that went through `PREPARE TRANSACTION` reach the live table at its `COMMIT PREPARED`, and never for a `ROLLBACK PREPARED`. A live create is refused while a prepared transaction holds its source table, and the message names the transaction: end it with `COMMIT PREPARED` or `ROLLBACK PREPARED`, then run the create again. A live table that exists is not affected.

### Several servers and failover

`hosts` and `capture_hosts` list a primary and its standbys, as on MySQL: `hosts = ["pg-a:5432", "pg-b:5432"]` in place of `host` and `port`, `capture_hosts` in place of `capture_host` and `capture_port`. The engine's own connection goes to the server that is not in recovery, and `axialdb sources` names the server it is on.

- **The engine's slot is marked for failover**, and PostgreSQL copies it to a standby that is set up for it. The settings on the primary and on each standby (`synchronized_standby_slots` on the primary, `sync_replication_slots = on` on each standby) are in the Postgres shim package's guide, "Standbys, failover, backups, upgrades"; the engine warns in its log when a standby would not have the slot.
- **After a switchover,** or a failover of a primary that had `synchronized_standby_slots` set, capture goes on from the new primary's copy of the slot. Nothing is copied again.
- **After a failover without that setting, with the standby behind,** the live tables may hold changes the new primary never had. Every live table over one table of the source is read again and refuses queries until the read ends (`rescanning`, with the reason). A star stops, and its status says to drop it and create it again.
- **When no listed server holds the engine's slot,** the engine makes a new one, and every live table over one table is read again and answers as it was meanwhile (`rereading`); a star stops. While a server that might hold the slot does not answer, capture waits and makes no slot, and `axialdb sources` names that server.
- **An old primary started again as a writable server** is not followed, and the tables go on with the new primary.
- **Capture from a standby** (`capture_hosts`): the slot is that standby's own and is not copied to the others. Capture stays on the standby that holds the slot, also when that standby or another one is promoted.

---

## MongoDB

A live Mongo table is made with `axialdb create-table <schema>.<table> --source <name> --mode live --query "SELECT ..."`. The query is a small SQL dialect that AxialDB reads; the collection is named in `FROM` with its database.

**What the server needs:** MongoDB **8.0 or newer**, as a **replica set** (one member is enough; a standalone server has no change stream). Sharded clusters are not supported. On each source collection, once, `changeStreamPreAndPostImages` enabled (`db.runCommand({ collMod: "orders", changeStreamPreAndPostImages: { enabled: true } })`). An oplog window longer than the longest time the engine is down, plus the time of a first copy. **What the engine needs:** an account with the `read` role on the source database, in the source's `uri`.

### The query

```sql
SELECT _id,
       CAST(customer_id AS BIGINT) AS customer_id,
       legal_name,
       address.city AS city,
       contacts[0].first_name AS first_contact
FROM crm.customers
WHERE address.state = 'GA' AND CAST(customer_id AS BIGINT) >= 100
```

- **`_id` is required**, under that name, and is the table's key. It is never cast or renamed; select it a second time for a typed copy (`CAST(_id AS BIGINT) AS id_value`). It is stored as text: an ObjectId as its 24 hex characters, a number as its digits, a document as plain JSON.
- **Two documents whose `_id` differ only in type are not supported.** AxialDB stores a key as text, so the number `1` and the text `"1"` are one key. A collection that holds both is refused at create, with a message that names the two values. On a live table a document that arrives later under the stored key of an existing row replaces that row, and nothing reports it. A collection is not expected to mix types in `_id`; do not make a live table over one that does.
- **Field paths:** a dot steps into a nested object, `[n]` reads an array element counted from 0. A missing field is `NULL`. A whole object or array as a column is stored as JSON text. A nested path without `AS` is named with `_` between its steps (`address_city`).
- **Types:** a field without `CAST` is text. `CAST(path AS BIGINT | DOUBLE | DECIMAL(p,s) | BOOLEAN | TIMESTAMP | DATE | VARCHAR)` gives a real column of that type. A value that is present and does not convert is an error, not `NULL`: the create is refused, or a live table becomes `failed` and names the document. Binary and other rare Mongo types are refused.
- **`WHERE`:** `= <> < <= > >=`, `IN`, `IS [NOT] NULL`, `AND`, `OR`, `NOT`, on field paths (cast or not) and literals of the same kind: `n = 5` is refused, `CAST(n AS BIGINT) = 5` and `n = '5'` are accepted. A `TIMESTAMP` literal carries its zone (`'2026-02-01T00:00:00Z'`). A whole array or object is not compared; pick an element or a field.
- **Names** are lowercased (`AS firstName` is `firstname`). Two columns of one name are refused. A name with other characters is written in double quotes: `"first-name" AS first_name`, `FROM "orders-2024"`.
- **At most 100 columns**, `_id` counted, as on MySQL and PostgreSQL. A snapshot has no such limit.
- **Refused:** `SELECT *`, joins, `GROUP BY`, `ORDER BY`, `LIMIT`, functions other than `CAST`. Join or reshape in MongoDB: write the result into a collection with `$merge` on your own schedule, and make the live table from that collection. A collection written by `$out` cannot be followed. A MongoDB view (`createView`) can be a snapshot table only.

### Changes on the source

| On the source collection | The live table |
|--------------------------|----------------|
| Insert, update, replace, delete | Applied: a document that matches the `WHERE` is the row, one that no longer matches leaves the table |
| Drop or rename of the collection, drop of the database | Stops: `failed`, saying the collection was dropped or renamed (for a drop of the database too: MongoDB reports the drop of each collection first). Create the table again |
| The engine is down for longer than the oplog keeps | Read again: the change stream cannot resume, so every live table of that database is read again from the collection and answers as it was meanwhile (`rereading`, with the reason); a table whose collection is gone stops (`failed`) |
