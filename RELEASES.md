# Published releases

Artifact checksums and install docs for each drop. Each zip is attached to its [GitHub Release](https://github.com/AxialDB/releases/releases). The zips are not stored in git.

**7.0.0** is the current free release: 5 tables, 2 of them live, under [TERMS.md](TERMS.md). It has three packages for each system. The **engine** package (engine, `axialdb` command line, ODBC and JDBC drivers) is attached to the `engine/v7.0.0` release; install guides in [engine/](engine/). The optional **MySQL shim** package (the plugin for MySQL 9.7.0, 9.7.1, and 9.7.2, and its bridge) is attached to the `mysql/9.7/v7.0.0` release; install guides in [mysql/9.7/](mysql/9.7/). The optional **Postgres shim** package (the extension for PostgreSQL 17 and 18) is attached to the `postgres/v7.0.0` release; install guides in [postgres/](postgres/). Use the packages of the same version together.

| AxialDB | Package | Platform | Build-ID | Released | SHA256 (zip) | Release |
|---------|---------|----------|----------|----------|--------------|---------|
| 7.0.0 | Engine | windows-x64 | 20261224-001 | 2026-12-24 | `f230802b…a9cbe` | [engine/v7.0.0](https://github.com/AxialDB/releases/releases/tag/engine/v7.0.0) · [notes](release-notes/engine-v7.0.0.md) |
| 7.0.0 | Engine | linux-x64 | 20261224-001 | 2026-12-24 | `8f4575c3…788eb` | [engine/v7.0.0](https://github.com/AxialDB/releases/releases/tag/engine/v7.0.0) · [notes](release-notes/engine-v7.0.0.md) |
| 7.0.0 | MySQL 9.7 shim | windows-x64 | 20261223-003 | 2026-12-24 | `64d01557…8e4e2` | [mysql/9.7/v7.0.0](https://github.com/AxialDB/releases/releases/tag/mysql/9.7/v7.0.0) · [notes](release-notes/mysql-9.7-v7.0.0.md) |
| 7.0.0 | MySQL 9.7 shim | linux-x64 | 20261223-003 | 2026-12-24 | `858af58c…5acaf` | [mysql/9.7/v7.0.0](https://github.com/AxialDB/releases/releases/tag/mysql/9.7/v7.0.0) · [notes](release-notes/mysql-9.7-v7.0.0.md) |
| 7.0.0 | Postgres shim | windows-x64 | 20261223-003 | 2026-12-24 | `f5de1d71…1b28f` | [postgres/v7.0.0](https://github.com/AxialDB/releases/releases/tag/postgres/v7.0.0) · [notes](release-notes/postgres-v7.0.0.md) |
| 7.0.0 | Postgres shim | linux-x64 | 20261223-003 | 2026-12-24 | `c520f8c5…090ac` | [postgres/v7.0.0](https://github.com/AxialDB/releases/releases/tag/postgres/v7.0.0) · [notes](release-notes/postgres-v7.0.0.md) |
| 6.0.0 | Engine | windows-x64 | 20261027-001 | 2026-10-27 | `e2261228…6fde7` | [engine/v6.0.0](https://github.com/AxialDB/releases/releases/tag/engine/v6.0.0) · [notes](release-notes/engine-v6.0.0.md) |
| 6.0.0 | Engine | linux-x64 | 20261027-001 | 2026-10-27 | `f9daf76b…fb3b7` | [engine/v6.0.0](https://github.com/AxialDB/releases/releases/tag/engine/v6.0.0) · [notes](release-notes/engine-v6.0.0.md) |
| 6.0.0 | MySQL 9.7 shim | windows-x64 | 20261026-002 | 2026-10-27 | `26850543…e146d` | [mysql/9.7/v6.0.0](https://github.com/AxialDB/releases/releases/tag/mysql/9.7/v6.0.0) · [notes](release-notes/mysql-9.7-v6.0.0.md) |
| 6.0.0 | MySQL 9.7 shim | linux-x64 | 20261026-002 | 2026-10-27 | `46671c7f…7e49e` | [mysql/9.7/v6.0.0](https://github.com/AxialDB/releases/releases/tag/mysql/9.7/v6.0.0) · [notes](release-notes/mysql-9.7-v6.0.0.md) |
| 5.0.0 | MySQL 9.7 | windows-x64 | 20260927-006 | 2026-09-27 | `5c65f7ea…95f0` | [v5.0.0](https://github.com/AxialDB/releases/releases/tag/mysql/9.7/windows/v5.0.0) · [notes](release-notes/mysql-9.7-windows-v5.0.0.md) |
| 5.0.0 | MySQL 9.7 | linux-x64 | 20260927-004 | 2026-09-27 | `294b01d4…8aaf` | [v5.0.0](https://github.com/AxialDB/releases/releases/tag/mysql/9.7/linux/v5.0.0) · [notes](release-notes/mysql-9.7-linux-v5.0.0.md) |

Full checksums: [manifests/](manifests/).

Install 7.0.0: engine [Windows](engine/windows/README.md) · [Linux](engine/linux/README.md); MySQL shim [Windows](mysql/9.7/windows/README.md) · [Linux](mysql/9.7/linux/README.md); Postgres shim [Windows](postgres/windows/README.md) · [Linux](postgres/linux/README.md)

The guides of 6.0.0 are in this repository's history: [engine and mysql/9.7 as of 6.0.0](https://github.com/AxialDB/releases/tree/2559072992895bfdefac383062ecad52acde3542).

5.0.0 is one zip with the engine and the plugin, and does not work with the packages of 6.0.0 or 7.0.0. Its guides and its plugins for MySQL 9.7.0, 9.7.1, and 9.7.2 are in this repository's history: [mysql/9.7 as of 5.0.0](https://github.com/AxialDB/releases/tree/bf11571bd7c7fdcbcc72247d51c5f8824916fc06/mysql/9.7).
