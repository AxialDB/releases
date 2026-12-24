# AxialDB ODBC driver

A read-only ODBC driver for `axialdb-engine`. Tableau, Power BI, Excel, and any other ODBC program use it to list AxialDB tables and run `SELECT`.

64-bit only. The driver is registered under the name **AxialDB**.

## Install

**Windows.** Put this folder where it will stay, then from an elevated PowerShell:

```powershell
.\register-axialdb-odbc.ps1
```

Windows records the path of `axialdb_odbc.dll`. Run the script again if you move the file. `.\register-axialdb-odbc.ps1 -Remove` takes the registration away.

If PowerShell answers that the script is not digitally signed, the zip was unpacked with the mark Windows puts on a browser download: `Unblock-File .\*.ps1` and run it again, or `powershell -ExecutionPolicy Bypass -File .\register-axialdb-odbc.ps1`. The same applies to `install-tableau-tdc.ps1` below.

**Linux.** Needs unixODBC (Debian and Ubuntu: `apt install unixodbc odbcinst`).

```bash
sudo bash register-axialdb-odbc.sh
```

The driver is copied to `/usr/local/lib/axialdb/` and registered for every user. `sudo bash register-axialdb-odbc.sh --remove` takes it away.

## Connect

```text
Driver={AxialDB};Server=127.0.0.1;Port=9742;DbIdentity=sales;
```

| Keyword | Meaning |
|---------|---------|
| `Server` | The engine's host. Default `127.0.0.1`. |
| `Port` | The engine's port. Default `9742`. |
| `DbIdentity` | Optional. The AxialDB schema this connection works in. `Schema` and `Database` mean the same. |
| `PWD` | The engine's client secret (`client_secret` under `[access]` in the engine's config). An engine asks callers from other machines for it. The user name is ignored. |
| `TlsCa` | Path of a PEM file with the engine's certificate. Setting it encrypts the connection. |
| `AllowRemote` | `1` to connect to an engine on another machine. Without it the driver only connects to this machine. |
| `ConnectTimeout` | Seconds to wait for the engine. Default `10`. |

BI tools show AxialDB schemas as databases. Without `DbIdentity` a connection lists the tables of every schema, and a query names a table as `schema.table`. With `DbIdentity` the connection works in that schema: its tables are listed, and a query names them without a prefix. Either way a query can name a table of any schema as `schema.table`, so one connection, and one query, can join tables from two schemas:

```sql
SELECT c.state, COUNT(*) AS order_lines
FROM shop.order_lines_live o
JOIN crm.customers_live c ON c.customer_id = o.customer_id
GROUP BY c.state
```

On Linux, try a connection with `isql -k "Driver={AxialDB};Server=127.0.0.1;Port=9742;DbIdentity=sales;"`.

## Tableau Desktop

Tableau needs the customization file `axialdb_odbc.tdc`, which tells it how this driver behaves. Without it Tableau does not work well with the driver.

1. Run `.\install-tableau-tdc.ps1` (no administrator rights needed), or copy `axialdb_odbc.tdc` into `Documents\My Tableau Repository\Datasources` yourself.
2. Close Tableau completely and start it again.
3. Connect, More, Other Databases (ODBC), Driver: AxialDB. To work in one schema, put `DbIdentity=<schema>;` into **String Extras**. Leave it out to reach every schema from this connection: a join of tables from two schemas then runs in the engine, where two connections make Tableau fetch both tables and join them itself.

Tableau's `log.txt` (in `My Tableau Repository\Logs`) has a line "Found matching TDC" that names the file when it is in use.

Use a **Live** connection for large tables, so that the grouping runs in the engine.

## Power BI Desktop

Get Data, ODBC, with the connection string above (or a DSN). Power BI imports what it reads, so for a large or wide table give it a query that returns only the columns and rows the report needs (Advanced options, SQL statement).

## Excel

Excel for Windows, 64-bit (the 64-bit Office; 32-bit Office cannot load the driver). Excel for Mac and Excel on the web have no ODBC driver to load.

**Get Data.** Data, Get Data, From Other Sources, From ODBC. Data source name: `(None)`; under Advanced options, Connection string: the string above. Pick tables in the navigator, or give a query under Advanced options, SQL statement. Like Power BI, Excel imports what it reads: for a large or wide table, give a query that returns only what the sheet needs. Data, Refresh All reads again.

**Microsoft Query, the Data Connection Wizard, VBA and ADO** list or name DSNs. The install makes none: make one in ODBC Data Sources (64-bit), Add, AxialDB, or from PowerShell:

```powershell
Add-OdbcDsn -Name "AxialDB" -DriverName "AxialDB" -DsnType User -Platform 64-bit -SetPropertyValue @("Server=127.0.0.1", "Port=9742")
```

Microsoft Query, VBA and ADO read text in the Windows code page: a character the code page lacks shows as `?`. Get Data keeps every character.


## SQL

The driver takes ODBC's SQL: standard SQL with double quotes for names, ODBC's escapes (`{fn UCASE(s)}`, `{d '2024-06-01'}`, `{ts '2024-06-01 10:00:00'}`, at any depth) and ODBC's scalar functions, with the meanings of Microsoft's ODBC reference: `LENGTH` counts characters without trailing blanks, `LOG` is the natural logarithm, `WEEK` is the ISO week (1 to 53, Monday first), `TIMESTAMPDIFF` in months counts the month boundaries crossed. MySQL's names of those functions work too (`IF`, `DATE_FORMAT`, `GROUP_CONCAT`). Each is put into the engine's spelling and the engine runs the statement; a function the engine does not have is refused with the engine's message. The full list, and the engine's own functions, is in `sql-dialect.md` beside the engine.

**Parameters.** A statement may hold `?` markers, bound with `SQLBindParameter` (or `SQLBindParam`) and sent with the statement, prepared or run directly, as many times as the program likes. A parameter means what its literal means in its place: the engine binds each value with its own type, so a timestamp beside a `DATE` column compares as a timestamp, as `TIMESTAMP '...'` there does, and text is text, as `'...'` is. A date, a time, or a timestamp is one when it is bound as one: its C structure, or text bound with a date or time SQL type. The driver takes input parameters, one set per run; output parameters, arrays of parameters (`SQL_ATTR_PARAMSET_SIZE` above 1), and values sent in parts with `SQLPutData` are refused with a message saying so, and `SQLDescribeParam` is not offered.

## Trace

For a support question, the driver can write what a program asks of it to a file: set the environment variable `AXIALDB_ODBC_TRACE=1` (the file is `%TEMP%\axialdb_odbc_trace.log`, or the path in `AXIALDB_ODBC_TRACE_FILE`) for the program, then start it. Unset it afterwards; nothing the driver ships sets it.

## What the driver does not do

- It does not write. `INSERT`, `UPDATE`, `DELETE`, and DDL are refused. Tables are created with the `axialdb` command line, or inside MySQL or PostgreSQL with a shim.
- 32-bit programs cannot load it.
