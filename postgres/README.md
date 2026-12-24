# AxialDB for PostgreSQL 17 and 18 (Postgres shim package)

The Postgres shim package: the AxialDB extension for PostgreSQL 17 (17.5 or later) and 18, which lets a PostgreSQL server create and query AxialDB tables from inside PostgreSQL. The tables live in the AxialDB engine, which comes in its own package: install that first ([../engine/](../engine/)). The current release is 7.0.0, attached to the [`postgres/v7.0.0`](https://github.com/AxialDB/releases/releases/tag/postgres/v7.0.0) release.

The package is optional. The engine alone makes tables from a PostgreSQL server too, also from a managed service that does not load custom extensions.

Each folder holds the documents of that system's zip, as they are in the zip.

| Doc | Windows x64 | Linux x64 |
|-----|-------------|-----------|
| Install the extension, point it at the engine, first tables, standbys and backups | [windows/README.md](windows/README.md) | [linux/README.md](linux/README.md) |
| This server's settings | [windows/axialdb-shim.toml](windows/axialdb-shim.toml) | [linux/axialdb-shim.toml](linux/axialdb-shim.toml) |
| Terms and notices | [windows/TERMS.md](windows/TERMS.md), [windows/THIRD-PARTY-NOTICES.md](windows/THIRD-PARTY-NOTICES.md) | [linux/TERMS.md](linux/TERMS.md), [linux/THIRD-PARTY-NOTICES.md](linux/THIRD-PARTY-NOTICES.md) |

In the engine package: what a live table can be ([live-tables.md](../engine/linux/live-tables.md)), and the SQL a read may use ([sql-dialect.md](../engine/linux/sql-dialect.md), [reads.md](../engine/linux/reads.md)).
