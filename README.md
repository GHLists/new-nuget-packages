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

## Latest list — 2026-11-30 16:18 UTC

New packages created between 2026-11-30 15:22 UTC and 2026-11-30 16:18 UTC.

[Full CSV](data/new-nuget-packages-2026-11-30T16-18-48-65332Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-11-30 15:25:59 | [FreakyKit.Forge.Templates](https://www.nuget.org/packages/FreakyKit.Forge.Templates) | 1.5.3-pre | FreakyAli | dotnet new templates for Forge, the compile-time object mapper. `dotnet new for… |
| 2026-11-30 15:35:30 | [CrissCross.Plot.Core](https://www.nuget.org/packages/CrissCross.Plot.Core) | 6.0.0 | Chris Pulman | CrissCross Plot is a free and open-source plotting library for .NET. This packa… |
| 2026-11-30 15:43:02 | [Pondhawk.One.Sdk](https://www.nuget.org/packages/Pondhawk.One.Sdk) | 4.4.0 | Pond Hawk Technologies Inc. | Pondhawk One SDK: builds and missions in the repository bucket, deploying, roll… |
| 2026-11-30 15:46:39 | [Ferrous.Templates](https://www.nuget.org/packages/Ferrous.Templates) | 1.7.3 | Ferrous.Templates | dotnet new templates pre-wired with Ferrous, Central Package Management, lockfi… |
| 2026-11-30 15:46:40 | [Ferrous.Testing](https://www.nuget.org/packages/Ferrous.Testing) | 1.7.3 | Brad Westness | Rust-grade testing utilities for .NET: in-memory compile-fail assertions (Compi… |
| 2026-11-30 15:48:28 | [DotNetDiag.HealthChecks.KurrentDB](https://www.nuget.org/packages/DotNetDiag.HealthChecks.KurrentDB) | 11.0.3 | Xabaril Contributors | HealthChecks.KurrentDB is the health check package for KurrentDB, using the gRP… |
| 2026-11-30 15:58:25 | [SharpOra](https://www.nuget.org/packages/SharpOra) | 0.1.0 | SharpOra contributors | Fully managed thin ADO.NET driver for Oracle Database. Speaks the Oracle Net (T… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
