# AxialDB JDBC driver

A read-only JDBC driver for `axialdb-engine`. DBeaver and other Java programs use it to list AxialDB schemas and tables and run `SELECT`.

Two files, kept in the same folder:

- `axialdb-jdbc.jar`
- the native library: `axialdb_jdbc.dll` on Windows, `libaxialdb_jdbc.so` on Linux

Needs Java 17 or later, 64-bit.

## Connect

```text
jdbc:axialdb://127.0.0.1:9742
jdbc:axialdb://127.0.0.1:9742/sales
```

- **Driver class:** `com.axialdb.jdbc.AxialDbDriver`
- **The path after the port** is the default schema for names without a prefix. `schema.table` works with or without it, so one query can join tables of several schemas.
- **User:** ignored.
- **Password:** the engine's client secret (`client_secret` under `[access]` in the engine's config). An engine asks callers from other machines for it. Leave it empty for an engine that has none.
- **Property `tlsCa`:** path of a PEM file with the engine's certificate. Setting it encrypts the connection.

The driver loads the native library from the folder that holds the jar. If it cannot, name the file with the Java option `-Daxialdb.native=<full path of the library>`.

## DBeaver

1. Database, Driver Manager, New.
2. Class name: `com.axialdb.jdbc.AxialDbDriver`
3. URL template: `jdbc:axialdb://{host}:{port}`
4. Libraries: add `axialdb-jdbc.jar`.
5. New connection: the engine's host, port `9742`, any user name, and the client secret as the password when the engine has one.

## Column types

A date, timestamp, or decimal column is `DATE`, `TIMESTAMP`, or `DECIMAL` in the result set metadata. `getDate`, `getTimestamp`, `getBigDecimal`, and `getObject` return `java.sql.Date`, `java.sql.Timestamp`, and `java.math.BigDecimal`.

## SQL

Write the engine's SQL (`sql-dialect.md` beside the engine): `date_part('year', d)`, `string_agg(s, ',')`, `CAST(x AS BIGINT)`. JDBC's escapes are processed, as JDBC asks of a driver, and only they: `{fn UCASE(s)}`, `{fn TIMESTAMPDIFF(SQL_TSI_MONTH, a, b)}`, `{d '2024-06-01'}` and `{ts '...'}` mean what they mean in ODBC. A statement without an escape runs exactly as written. `Statement.setEscapeProcessing(false)` turns the escapes off, and `Connection.nativeSQL(sql)` shows the statement the engine will run.

## Parameters

A `PreparedStatement` may hold `?` markers. They are numbered in the order of the text, as in ODBC, and the values go with the statement, run as many times as the program likes; a value stays set until it is set again or `clearParameters()`. A parameter means what its literal means in its place, as through the ODBC driver. `setInt`, `setLong` and the other integer setters give an integer; `setDouble` and `setFloat` a floating-point number (`1.1f` is 1.1); `setBigDecimal` a decimal; `setString` text; `setBytes` bytes; `setBoolean` a boolean; `setNull` NULL. `setDate`, `setTime` and `setTimestamp` give the local date or time in the JVM's zone, as JDBC asks, or in the zone of the `Calendar` they are given; `setObject` takes these types and `LocalDate`, `LocalTime` and `LocalDateTime`. Text passed to `setObject` as `Types.DATE`, `TIME` or `TIMESTAMP` is that type. Streams, `Clob` and `Blob` are read whole as text or bytes. A run with a marker that has no value is refused with SQLSTATE 07001. Refused, saying so: a value with a zone or an offset (`OffsetDateTime`, `ZonedDateTime`, `Instant`), `Array`, `Ref`, `RowId` and `SQLXML`. `getParameterMetaData()` gives the count; the engine does not describe the parameters' types.

## What the driver does not do

It does not write. Tables are created with the `axialdb` command line, or inside MySQL or PostgreSQL with a shim.
