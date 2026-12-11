# New NuGet packages

Hourly lists of packages newly created on
[nuget.org](https://www.nuget.org/), built from the [v3 catalog](
https://api.nuget.org/v3/catalog0/index.json) of every package operation
nuget.org publishes. Each package touched in the window is checked against
its registration index, whose earliest `published` timestamp decides whether
the package was created inside the window.
A GitHub Actions workflow runs every hour, fetches the packages created since
the previous list and commits one CSV per run to [`data/`](data/), e.g.
[`data/new-nuget-packages-<timestamp>.csv`](data/).

Read the latest list below.

## Latest list — 2026-12-11 11:21 UTC

New packages created between 2026-12-11 10:20 UTC and 2026-12-11 11:21 UTC.

[Full CSV](data/new-nuget-packages-2026-12-11T11-21-13-350861Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-11 10:26:16 | [Aph](https://www.nuget.org/packages/Aph) | 0.1.0 | APPHOUSE SRL | Shared building blocks of the APPHOUSE .NET applications. |
| 2026-12-11 10:38:40 | [Defra.Livestock.Sdk.Storage.Postgres](https://www.nuget.org/packages/Defra.Livestock.Sdk.Storage.Postgres) | 0.1.0 | Defra | PostgreSQL connection set-up for Livestock Information Service (LIS) .NET servi… |
| 2026-12-11 10:38:40 | [Defra.Livestock.Sdk.Storage.Mongo](https://www.nuget.org/packages/Defra.Livestock.Sdk.Storage.Mongo) | 0.1.0 | Defra | MongoDB setup for Livestock Information Service (LIS) .NET services: a client f… |
| 2026-12-11 10:50:51 | [OfflineSql.AdoNet](https://www.nuget.org/packages/OfflineSql.AdoNet) | 0.1.0 | Ahmed1Galal | An ADO.NET library that enables SQL Server clients to operate offline and synch… |
| 2026-12-11 10:57:25 | [ZoneTree.Sql](https://www.nuget.org/packages/ZoneTree.Sql) | 1.0.0 | Ahmed Yasin Koculu | ZoneTree.Sql is an embedded SQL database for .NET built on ZoneTree: SQLite syn… |
| 2026-12-11 10:57:56 | [ZoneTree.Sql.Cli](https://www.nuget.org/packages/ZoneTree.Sql.Cli) | 1.0.0 | Ahmed Yasin Koculu | ztsql: an interactive shell for ZoneTree.Sql databases. |
| 2026-12-11 10:58:47 | [ZoneTree.Sql.Cli.linux-arm64](https://www.nuget.org/packages/ZoneTree.Sql.Cli.linux-arm64) | 1.0.0 | Ahmed Yasin Koculu | ztsql: an interactive shell for ZoneTree.Sql databases. |
| 2026-12-11 10:59:08 | [ZoneTree.Sql.Cli.linux-x64](https://www.nuget.org/packages/ZoneTree.Sql.Cli.linux-x64) | 1.0.0 | Ahmed Yasin Koculu | ztsql: an interactive shell for ZoneTree.Sql databases. |
| 2026-12-11 10:59:23 | [ZoneTree.Sql.Cli.osx-arm64](https://www.nuget.org/packages/ZoneTree.Sql.Cli.osx-arm64) | 1.0.0 | Ahmed Yasin Koculu | ztsql: an interactive shell for ZoneTree.Sql databases. |
| 2026-12-11 10:59:53 | [ZoneTree.Sql.Cli.win-x64](https://www.nuget.org/packages/ZoneTree.Sql.Cli.win-x64) | 1.0.0 | Ahmed Yasin Koculu | ztsql: an interactive shell for ZoneTree.Sql databases. |
| 2026-12-11 11:00:10 | [ZoneTree.Sql.Cli.osx-x64](https://www.nuget.org/packages/ZoneTree.Sql.Cli.osx-x64) | 1.0.0 | Ahmed Yasin Koculu | ztsql: an interactive shell for ZoneTree.Sql databases. |
| 2026-12-11 11:01:18 | [ZoneTree.Sql.Cli.any](https://www.nuget.org/packages/ZoneTree.Sql.Cli.any) | 1.0.0 | Ahmed Yasin Koculu | ztsql: an interactive shell for ZoneTree.Sql databases. |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
