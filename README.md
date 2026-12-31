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

## Latest list — 2026-12-31 21:21 UTC

New packages created between 2026-12-31 20:19 UTC and 2026-12-31 21:21 UTC.

[Full CSV](data/new-nuget-packages-2026-12-31T21-21-59-117375Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-31 20:22:03 | [SqlTidy](https://www.nuget.org/packages/SqlTidy) | 0.1.0 | Ashkar | Formats T-SQL code and keeps your comments. |
| 2026-12-31 20:26:59 | [WpfAttune](https://www.nuget.org/packages/WpfAttune) | 1.0.0 | Sandor Cseri | WPF extensions for owned dialogs, progress bars and dedicated STA worker thread… |
| 2026-12-31 20:28:03 | [Excext](https://www.nuget.org/packages/Excext) | 1.0.0 | Sandor Cseri | Excel automation extensions for workbooks, worksheets and tables in .NET on Win… |
| 2026-12-31 20:31:07 | [CanDbcSharp](https://www.nuget.org/packages/CanDbcSharp) | 1.0.0 | Sandor Cseri | CAN DBC parsing, data table exchange and export for .NET applications. |
| 2026-12-31 20:32:24 | [Stemplite](https://www.nuget.org/packages/Stemplite) | 1.0.0 | Sandor Cseri | Lightweight text template engine with reflection-based expressions and control… |
| 2026-12-31 21:01:53 | [Report.Core](https://www.nuget.org/packages/Report.Core) | 1.0.0 | BatOrshikh | Report model, .rpt file format and engine. No UI dependency. |
| 2026-12-31 21:01:54 | [Report.Viewer](https://www.nuget.org/packages/Report.Viewer) | 1.0.0 | BatOrshikh | Report viewer control for Avalonia 11. |
| 2026-12-31 21:01:55 | [Report.Designer](https://www.nuget.org/packages/Report.Designer) | 1.0.0 | BatOrshikh | Report designer control for Avalonia 11. |
| 2026-12-31 21:01:55 | [Report.Data.Sql](https://www.nuget.org/packages/Report.Data.Sql) | 1.0.0 | BatOrshikh | Database drivers for reports: SQLite, PostgreSQL, SQL Server and MySQL. |
| 2026-12-31 21:01:56 | [Report.Rendering](https://www.nuget.org/packages/Report.Rendering) | 1.0.0 | BatOrshikh | Draws and exports reports with SkiaSharp. No UI dependency. |
| 2026-12-31 21:07:49 | [go.runtime.cgo](https://www.nuget.org/packages/go.runtime.cgo) | 1.26.12.3 | go2cs Authors | go.runtime.cgo (net10.0 - Release) -- C# project converted from Go source |
| 2026-12-31 21:08:22 | [moNet.Outcome](https://www.nuget.org/packages/moNet.Outcome) | 0.1.0 | Michael Smith | Outcome<TValue>: a value or a Failure, so that failing needs no exception and s… |
| 2026-12-31 21:08:31 | [ForceSdr](https://www.nuget.org/packages/ForceSdr) | 0.1.0 | shahrier | Native-AOT-friendly C#/.NET 10 port of Salesforce source-deploy-retrieve (API 6… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
