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

## Latest list — 2026-12-25 15:22 UTC

New packages created between 2026-12-25 14:21 UTC and 2026-12-25 15:22 UTC.

[Full CSV](data/new-nuget-packages-2026-12-25T15-22-24-851849Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-25 14:26:21 | [Niobium.Platform.Notification.Email.SendGrid](https://www.nuget.org/packages/Niobium.Platform.Notification.Email.SendGrid) | 5.0.144 | Niobium | SendGrid template and attachment notification adapter for .NET. |
| 2026-12-25 14:26:22 | [Niobium.SNS](https://www.nuget.org/packages/Niobium.SNS) | 5.0.144 | Niobium | Infrastructure-independent social network capabilities for .NET applications. |
| 2026-12-25 14:48:14 | [BraidDB](https://www.nuget.org/packages/BraidDB) | 1.0.0 | BraidDB | BraidDB core — a POCO-first, SQLite-class embedded graph database for .NET. |
| 2026-12-25 14:49:13 | [BraidDB.Cli](https://www.nuget.org/packages/BraidDB.Cli) | 1.0.0 | BraidDB.Cli | Command-line tooling for BraidDB (command: braid). |
| 2026-12-25 14:49:43 | [BraidDB.Legacy.SliccDb](https://www.nuget.org/packages/BraidDB.Legacy.SliccDb) | 1.0.0 | BraidDB.Legacy.SliccDb | One-way, bounded read-only importer for legacy SliccDB snapshots (.sliccdb/.sic… |
| 2026-12-25 14:50:12 | [BraidDB.Mapping.Generator](https://www.nuget.org/packages/BraidDB.Mapping.Generator) | 1.0.0 | BraidDB.Mapping.Generator | Compile-time POCO mapping generator for BraidDB (build-time only; no runtime de… |
| 2026-12-25 14:50:39 | [BraidDB.Query](https://www.nuget.org/packages/BraidDB.Query) | 1.0.0 | BraidDB.Query | Optional GQL-aligned, Cypher-compatible text query surface for BraidDB. |
| 2026-12-25 14:57:51 | [SkeinDB](https://www.nuget.org/packages/SkeinDB) | 1.1.0 | SkeinDB contributors | SQLite-class embedded vector database for .NET with a POCO-first API. |
| 2026-12-25 14:59:13 | [Hyperbee.Migrations.Providers.Sqlite](https://www.nuget.org/packages/Hyperbee.Migrations.Providers.Sqlite) | 4.1.0 | Stillpoint Software, Inc. | SQLite provider for Hyperbee.Migrations. Versioned, journaled migration framewo… |
| 2026-12-25 14:59:17 | [Hyperbee.Migrations.Providers.Sqlite.Squash](https://www.nuget.org/packages/Hyperbee.Migrations.Providers.Sqlite.Squash) | 4.1.0 | Stillpoint Software, Inc. | SQLite ISquashProvider implementation for the hyperbee-migrations CLI. Referenc… |
| 2026-12-25 14:59:44 | [SkeinDB.Cli](https://www.nuget.org/packages/SkeinDB.Cli) | 1.1.0 | SkeinDB contributors | Command-line tool for SkeinDB. |
| 2026-12-25 15:00:02 | [SkeinDB.Sql](https://www.nuget.org/packages/SkeinDB.Sql) | 1.1.0 | SkeinDB contributors | Optional read-only SQLite SQL query surface for SkeinDB (table-valued vector/te… |
| 2026-12-25 15:00:24 | [SkeinDB.VectorData](https://www.nuget.org/packages/SkeinDB.VectorData) | 1.1.0 | SkeinDB contributors | Microsoft.Extensions.VectorData (MEVD) adapter for SkeinDB. |
| 2026-12-25 15:04:04 | [PorulChunker](https://www.nuget.org/packages/PorulChunker) | 0.1.0 | Elavarasan Thamizharasan | Structure-aware, adaptive RAG chunking SDK for .NET with hybrid ONNX semantic b… |
| 2026-12-25 15:07:12 | [WPFLiquidGlass.Materials](https://www.nuget.org/packages/WPFLiquidGlass.Materials) | 0.1.0 | 刘冲 | A WPF backdrop material with blur, edge refraction, dispersion, and highlights. |
| 2026-12-25 15:08:54 | [PicoDB](https://www.nuget.org/packages/PicoDB) | 0.1.4 | cnefan31 | PicoDB - Native AOT friendly embedded document database, independently derived… |
| 2026-12-25 15:08:54 | [PicoDB.Compat](https://www.nuget.org/packages/PicoDB.Compat) | 0.1.4 | cnefan31 | JIT-only IQueryable/LINQ compatibility layer for PicoDB (not included in the AO… |
| 2026-12-25 15:14:47 | [DYRES.Core](https://www.nuget.org/packages/DYRES.Core) | 1.0.0 | Liuham Dynamics Limited | Core DTOs, entities, enums, options, and contracts for DYRES. |
| 2026-12-25 15:15:08 | [DYRES.Sdk](https://www.nuget.org/packages/DYRES.Sdk) | 1.0.0 | Liuham Dynamics Limited | Official .NET SDK for DYRES: REST and gRPC client for authentication, MFA, cach… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
