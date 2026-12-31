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

## Latest list — 2026-12-31 02:19 UTC

New packages created between 2026-12-31 01:22 UTC and 2026-12-31 02:19 UTC.

[Full CSV](data/new-nuget-packages-2026-12-31T02-19-00-909671Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-31 01:28:45 | [Planter](https://www.nuget.org/packages/Planter) | 0.4.0 | Planter | A* planner over a Prolog-style fact store, searching forward or backward: STRIP… |
| 2026-12-31 01:28:46 | [Planter.Storage](https://www.nuget.org/packages/Planter.Storage) | 0.4.0 | Planter.Storage | Storage port for Planter: the IStateStore contract, the documented state serial… |
| 2026-12-31 01:28:46 | [Planter.Storage.Files](https://www.nuget.org/packages/Planter.Storage.Files) | 0.4.0 | Planter.Storage.Files | The file-system adapter for Planter.Storage: FileStateStore, a durable, single-… |
| 2026-12-31 01:33:17 | [Apply.Fabric.Sync.Postgres](https://www.nuget.org/packages/Apply.Fabric.Sync.Postgres) | 0.5.0 | Apply AS | Durable Postgres stores for Apply.Fabric.Sync API write calls, per-sync advisor… |
| 2026-12-31 01:35:51 | [IanLucas.CSM](https://www.nuget.org/packages/IanLucas.CSM) | 0.2.0 | Ian Lucas | Sends events from SwiftlyS2 and CounterStrikeSharp plugins to your platform, an… |
| 2026-12-31 01:37:53 | [AmbesaSql.Migration](https://www.nuget.org/packages/AmbesaSql.Migration) | 1.0.0 | Sergi Ortiz Gómez | Converts the SQL of SQL Server, PostgreSQL, MySQL, MariaDB, Oracle, SQLite and… |
| 2026-12-31 01:40:58 | [FrostNova.Core.ExcelWork.OpenXml](https://www.nuget.org/packages/FrostNova.Core.ExcelWork.OpenXml) | 0.0.1 | R.Sugishita | Excel (.xlsx) template editing for FrostNova built directly on the Open XML SDK… |
| 2026-12-31 01:41:00 | [FrostNova.Core.ExcelWork.SharePoint](https://www.nuget.org/packages/FrostNova.Core.ExcelWork.SharePoint) | 0.0.1 | R.Sugishita | Edits Excel workbooks on SharePoint and OneDrive for Business with FrostNova.Co… |
| 2026-12-31 01:41:04 | [FrostNova.Core.ExcelWork.SharePoint.Host](https://www.nuget.org/packages/FrostNova.Core.ExcelWork.SharePoint.Host) | 0.0.1 | R.Sugishita | Lets programs in other languages use FrostNova.Core.ExcelWork.SharePoint: reque… |
| 2026-12-31 01:46:26 | [AntChain.SDK.OFFERS](https://www.nuget.org/packages/AntChain.SDK.OFFERS) | 1.0.0 | Ant Chain, Inc | Ant Chain OFFERS SDK Library for .NET |
| 2026-12-31 01:53:46 | [Sundex.Scripting](https://www.nuget.org/packages/Sundex.Scripting) | 0.0.1-n202612310135… | Sundex contributors | Sundex graphics, UI and game development libraries for .NET. |
| 2026-12-31 01:58:26 | [Xrpl.Core](https://www.nuget.org/packages/Xrpl.Core) | 1.0.0 | Chris Will, Denis Angell, Ale… | Transport and shared helpers of the XrplCSharp client libraries |
| 2026-12-31 02:04:02 | [GdNet.ApiLandingPage](https://www.nuget.org/packages/GdNet.ApiLandingPage) | 1.26.1 | GdNet.AspNetCore.ApiLandingPa… | Package Description |
| 2026-12-31 02:05:19 | [AnonSession](https://www.nuget.org/packages/AnonSession) | 0.3.2 | Bytewave | Provider-agnostic anonymous sessions and progressive account upgrades for .NET… |
| 2026-12-31 02:09:01 | [Xahau](https://www.nuget.org/packages/Xahau) | 1.0.0 | Chris Will, Denis Angell, Ale… | A C# library to interact with the Xahau network |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
