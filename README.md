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

## Latest list — 2026-12-07 06:18 UTC

New packages created between 2026-12-07 05:20 UTC and 2026-12-07 06:18 UTC.

[Full CSV](data/new-nuget-packages-2026-12-07T06-18-52-694424Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-07 05:21:59 | [ElegantObjects.Analyzers](https://www.nuget.org/packages/ElegantObjects.Analyzers) | 0.2.0 | ElegantObjects.Analyzers | Extensible Elegant Objects C# Roslyn analyzers with actionable diagnostics. |
| 2026-12-07 05:22:01 | [ElegantObjects.Cli](https://www.nuget.org/packages/ElegantObjects.Cli) | 0.2.0 | ElegantObjects.Cli | Agent-friendly Elegant Objects C# linter. |
| 2026-12-07 05:25:48 | [BlazorVirtualTagBox](https://www.nuget.org/packages/BlazorVirtualTagBox) | 1.0.0 | jluthi | A Virtual Tag Box built for .NET Blazor |
| 2026-12-07 05:53:13 | [Meadowlark.Foundation.DataProtection](https://www.nuget.org/packages/Meadowlark.Foundation.DataProtection) | 0.1.0 | Meadowlark Software | ASP.NET data protection keys shared by every process of a service, or by severa… |
| 2026-12-07 05:53:16 | [Meadowlark.Foundation.AppHost](https://www.nuget.org/packages/Meadowlark.Foundation.AppHost) | 0.1.0 | Meadowlark Software | What every Meadowlark service's Aspire app host shares: a Postgres database who… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
