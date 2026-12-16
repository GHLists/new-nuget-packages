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

## Latest list — 2026-12-16 09:22 UTC

New packages created between 2026-12-16 08:19 UTC and 2026-12-16 09:22 UTC.

[Full CSV](data/new-nuget-packages-2026-12-16T09-22-03-544035Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-16 08:21:56 | [Autopilot](https://www.nuget.org/packages/Autopilot) | 1.0.0 | Ihor Poliukhovych | Runs a Claude Code agent over a project's backlog behind a merge gate written i… |
| 2026-12-16 08:23:45 | [Scry.Server.Commands.PostgreSql](https://www.nuget.org/packages/Scry.Server.Commands.PostgreSql) | 0.8.1 | https://github.com/Papyrine/S… | Keeps the Scry command mailbox in PostgreSQL: every node of a deployment reads… |
| 2026-12-16 08:23:48 | [Scry.Server.Commands.SqlServer](https://www.nuget.org/packages/Scry.Server.Commands.SqlServer) | 0.8.1 | https://github.com/Papyrine/S… | Keeps the Scry command mailbox in SQL Server: every node of a deployment reads… |
| 2026-12-16 08:24:05 | [Moonwell.Melee](https://www.nuget.org/packages/Moonwell.Melee) | 0.63.0 | mdlsvensson | A melee start and a melee victory for Moonwell maps: the game's own melee rules… |
| 2026-12-16 08:25:07 | [SmartCore.Excel](https://www.nuget.org/packages/SmartCore.Excel) | 1.0.0 | SmartCore Contributors | Lightweight, cross-platform spreadsheet and reporting library with a dependency… |
| 2026-12-16 08:29:32 | [Saitec.Pdf](https://www.nuget.org/packages/Saitec.Pdf) | 3.0.1 | Saitec.Pdf | Pdf is a small PDF writer for business documents It lets you generate PDF docum… |
| 2026-12-16 08:30:58 | [RenderLabels.RenderScan](https://www.nuget.org/packages/RenderLabels.RenderScan) | 1.0.0 | RenderLabels.com | Industrial Offline 1D/2D Barcode Reader, 541-AI GS1 Validator, Digital Link 1.7… |
| 2026-12-16 08:37:41 | [Eva.UI](https://www.nuget.org/packages/Eva.UI) | 1.0.0 | EVA-Software | UI library of the EVA platform: Fluent windows, controls and themes for Revit p… |
| 2026-12-16 08:37:42 | [Eva.UI.Abstractions](https://www.nuget.org/packages/Eva.UI.Abstractions) | 1.0.0 | EVA-Software | Abstractions for Eva.UI. Based on WPF UI 4.3.0 (https://github.com/lepoco/wpfui… |
| 2026-12-16 08:40:28 | [NepaliCalendar.SambatKit](https://www.nuget.org/packages/NepaliCalendar.SambatKit) | 1.0.0 | NepaliCalendar.SambatKit | Convert and validate Bikram Sambat and Gregorian dates in .NET. |
| 2026-12-16 08:47:04 | [AF.FileStorage](https://www.nuget.org/packages/AF.FileStorage) | 1.0.1 | alessiofilippucci | Storage of uploaded files on disk for ASP.NET Core: blocks the types a browser… |
| 2026-12-16 08:55:14 | [Roamify](https://www.nuget.org/packages/Roamify) | 0.1.0 | Roamify | Client library for the Roamify partner API: eSIM catalog and orders, eSIM profi… |
| 2026-12-16 08:55:52 | [GigeVision.Avalonia](https://www.nuget.org/packages/GigeVision.Avalonia) | 1.0.0 | Touseef Elahi | Avalonia controls for GigE Vision cameras: image viewer with zoom, fit, pan and… |
| 2026-12-16 09:07:15 | [BorrowedTorch.Quests](https://www.nuget.org/packages/BorrowedTorch.Quests) | 0.1.0 | Vladyslav Pysarenko | Quests as graphs of nodes: objectives given, counted, timed, done and failed, j… |
| 2026-12-16 09:12:12 | [Relewise.Integrations.Umbraco.Commerce](https://www.nuget.org/packages/Relewise.Integrations.Umbraco.Commerce) | 17.2.0 | Relewise | Optional catalog mapping and behavioral tracking for Umbraco Commerce 17. |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
