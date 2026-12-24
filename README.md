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

## Latest list — 2026-12-24 04:20 UTC

New packages created between 2026-12-24 03:21 UTC and 2026-12-24 04:20 UTC.

[Full CSV](data/new-nuget-packages-2026-12-24T04-20-30-583569Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-24 03:26:44 | [DQD.MIDI](https://www.nuget.org/packages/DQD.MIDI) | 1.0.0 | logiclrd | .NET library abstracting MIDI 1.0 input and output across Windows, Linux and ma… |
| 2026-12-24 03:48:03 | [YAFNET.Orm](https://www.nuget.org/packages/YAFNET.Orm) | 1.0.0 | Ingo Herbote | Typed queries, inserts, updates and deletes from lambda expressions, the core w… |
| 2026-12-24 03:48:04 | [YAFNET.Orm.MySql](https://www.nuget.org/packages/YAFNET.Orm.MySql) | 1.0.0 | Ingo Herbote | The MySQL and MariaDB dialect |
| 2026-12-24 03:48:06 | [YAFNET.Orm.PostgreSQL](https://www.nuget.org/packages/YAFNET.Orm.PostgreSQL) | 1.0.0 | Ingo Herbote | The PostgreSQL dialect |
| 2026-12-24 03:48:07 | [YAFNET.Orm.SqlServer](https://www.nuget.org/packages/YAFNET.Orm.SqlServer) | 1.0.0 | Ingo Herbote | The SQL Server dialect |
| 2026-12-24 03:48:08 | [YAFNET.Orm.Sqlite](https://www.nuget.org/packages/YAFNET.Orm.Sqlite) | 1.0.0 | Ingo Herbote | The SQLite dialect with the driver System.Data.SQLite |
| 2026-12-24 03:48:10 | [YAFNET.Orm.Sqlite.Data](https://www.nuget.org/packages/YAFNET.Orm.Sqlite.Data) | 1.0.0 | Ingo Herbote | The SQLite dialect with the driver Microsoft.Data.Sqlite |
| 2026-12-24 03:49:25 | [aldirafa.VbTailwind](https://www.nuget.org/packages/aldirafa.VbTailwind) | 0.1.0 | aldirafa | ASP.NET Core website template for Visual Basic, with Tailwind CSS built in. No… |
| 2026-12-24 03:50:13 | [Codalus.DependencyValidation](https://www.nuget.org/packages/Codalus.DependencyValidation) | 1.0.0 | Codalus IDE contributors | Checks code against layer diagrams (.layerdiagram): each dependency between lay… |
| 2026-12-24 04:03:43 | [GameSharp.Interop](https://www.nuget.org/packages/GameSharp.Interop) | 1.0.0 | willbldn | A high-performance, thread-safe sub-allocator for contiguous, fixed-stride nati… |
| 2026-12-24 04:10:49 | [LabSync.Labware](https://www.nuget.org/packages/LabSync.Labware) | 0.1.0 | Lab Sync | Definitions of plates, tubes, racks and pipette tips, with every field precisel… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
