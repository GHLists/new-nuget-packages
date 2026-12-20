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

## Latest list — 2026-12-20 19:19 UTC

New packages created between 2026-12-20 18:43 UTC and 2026-12-20 19:19 UTC.

[Full CSV](data/new-nuget-packages-2026-12-20T19-19-58-38998Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-20 18:44:02 | [Loqman.BuildingBlocks](https://www.nuget.org/packages/Loqman.BuildingBlocks) | 1.0.0 | loqman1400 | Complete Loqman BuildingBlocks toolkit: Domain, Application, and Infrastructure… |
| 2026-12-20 19:07:32 | [FACommands](https://www.nuget.org/packages/FACommands) | 1.9.0 | MineBartekSA, Hiarni, Zaicon | Fun and Admin Commands for TShock 6.2.1 for Terraria 1.4.5.8 |
| 2026-12-20 19:07:33 | [NkkinSoft.Sqlite](https://www.nuget.org/packages/NkkinSoft.Sqlite) | 2.0.0 | NkkinSoft | A modernized, faster, lighter fork of sqlite-net targeting .NET 10 and .NET 11… |
| 2026-12-20 19:07:34 | [NkkinSoft.Sqlite.Async](https://www.nuget.org/packages/NkkinSoft.Sqlite.Async) | 2.0.0 | NkkinSoft | Modern async API for NkkinSqlite with true async support where available. Uses… |
| 2026-12-20 19:07:36 | [NkkinSoft.Sqlite.RawProvider](https://www.nuget.org/packages/NkkinSoft.Sqlite.RawProvider) | 2.0.0 | NkkinSoft | NkkinSoft SQLite ORM using the NkkinSoft.Sqlite.Raw native interop fork. |
| 2026-12-20 19:07:37 | [NkkinSoft.Sqlite.SourceGenerators](https://www.nuget.org/packages/NkkinSoft.Sqlite.SourceGenerators) | 2.0.0 | NkkinSoft | Source generators for NkkinSqlite: compile-time ISQLiteTableMapping implementat… |
| 2026-12-20 19:09:31 | [PanoramicData.Screenplay](https://www.nuget.org/packages/PanoramicData.Screenplay) | 1.0.413 | Panoramic Data Limited | Screenplay and stage-play model for Fountain: an element model with stable bloc… |
| 2026-12-20 19:10:43 | [Boberry.DataAccess.Json](https://www.nuget.org/packages/Boberry.DataAccess.Json) | 4.0.0 | Larry Warrington | Lightweight data layer that stores each table as a JSON file in a local folder.… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
