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

## Latest list — 2026-12-03 18:19 UTC

New packages created between 2026-12-03 17:21 UTC and 2026-12-03 18:19 UTC.

[Full CSV](data/new-nuget-packages-2026-12-03T18-19-53-040552Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-03 17:30:02 | [Rhino.Sync.API](https://www.nuget.org/packages/Rhino.Sync.API) | 0.0.1-preview | MKS DTECH | The public API of Rhino Sync, MKS DTECH's real-time collaboration plug-in for R… |
| 2026-12-03 17:34:31 | [Pinicola.LinqValiMapper](https://www.nuget.org/packages/Pinicola.LinqValiMapper) | 0.1.0 | Vincent Rémond | Validate and map untrusted DTOs into valid domain models using C# LINQ query ex… |
| 2026-12-03 17:34:32 | [Pinicola.LinqValiMapper.AspNetCore](https://www.nuget.org/packages/Pinicola.LinqValiMapper.AspNetCore) | 0.1.0 | Vincent Rémond | ASP.NET Core integration for Pinicola.LinqValiMapper: Minimal API ValidationPro… |
| 2026-12-03 17:34:32 | [Pinicola.LinqValiMapper.DependencyInjection](https://www.nuget.org/packages/Pinicola.LinqValiMapper.DependencyInjection) | 0.1.0 | Vincent Rémond | Microsoft.Extensions.DependencyInjection assembly-scanning registration extensi… |
| 2026-12-03 17:51:24 | [KeePassXC.Kdbx](https://www.nuget.org/packages/KeePassXC.Kdbx) | 0.4.3 | gamba69 | Unofficial independent .NET 10 library for reading, creating and writing KDBX p… |
| 2026-12-03 17:57:54 | [StratumKit.ServiceDefaults.Caching](https://www.nuget.org/packages/StratumKit.ServiceDefaults.Caching) | 0.60.2 | Stratum | Stratum cache for services: HybridCache (in memory, plus Redis, Valkey or Garne… |
| 2026-12-03 18:00:20 | [Defuddle.Cli](https://www.nuget.org/packages/Defuddle.Cli) | 0.1.0 | hardkoded | The defuddle command-line tool: get the main content of any page as clean HTML… |
| 2026-12-03 18:00:21 | [Defuddle](https://www.nuget.org/packages/Defuddle) | 0.1.0 | hardkoded | Get the main content of any page as clean HTML or Markdown. A .NET port of defu… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
