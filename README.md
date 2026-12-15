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

## Latest list — 2026-12-15 14:20 UTC

New packages created between 2026-12-15 13:21 UTC and 2026-12-15 14:20 UTC.

[Full CSV](data/new-nuget-packages-2026-12-15T14-20-10-721275Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-15 13:32:57 | [FstSharp](https://www.nuget.org/packages/FstSharp) | 0.1.0 | Mikhail Ilyushin | Finite state transducer library for .NET. Dependency-free and AOT-compatible. |
| 2026-12-15 13:33:09 | [Vela.Avalonia.Mobile](https://www.nuget.org/packages/Vela.Avalonia.Mobile) | 0.3.0 | Vela.Avalonia Contributors | Mobile navigation, sheets, safe areas, and touch gestures for Vela.Avalonia. |
| 2026-12-15 13:40:39 | [DynamicDave.Umbraco.TranslationHealth](https://www.nuget.org/packages/DynamicDave.Umbraco.TranslationHealth) | 19.0.0 | DynamicDave | Shows which pages are translated, missing, outdated or unpublished per language… |
| 2026-12-15 13:48:13 | [CacheOrchestrator.AspNetCore.FusionCache](https://www.nuget.org/packages/CacheOrchestrator.AspNetCore.FusionCache) | 3.1.0 | Ales Marinsek | FusionCache Output Cache store for CacheOrchestrator.AspNetCore. |
| 2026-12-15 13:54:11 | [Doka.Graph](https://www.nuget.org/packages/Doka.Graph) | 10.0.0 | Dominic Kalkbrenner | Typed graph semantics and algorithms independent of Entity Framework Core. |
| 2026-12-15 13:54:53 | [Doka.EntityFrameworkCore.Graph](https://www.nuget.org/packages/Doka.EntityFrameworkCore.Graph) | 10.0.0 | Dominic Kalkbrenner | Typed graph mapping and host integration for Entity Framework Core. |
| 2026-12-15 13:55:33 | [Doka.EntityFrameworkCore.Graph.MySql](https://www.nuget.org/packages/Doka.EntityFrameworkCore.Graph.MySql) | 10.0.0 | Dominic Kalkbrenner | MySQL and MariaDB graph integration through the Doka EF Core provider. |
| 2026-12-15 13:56:14 | [Doka.EntityFrameworkCore.Graph.Postgres](https://www.nuget.org/packages/Doka.EntityFrameworkCore.Graph.Postgres) | 10.0.0 | Dominic Kalkbrenner | PostgreSQL integration for the shared typed EF Core graph execution. |
| 2026-12-15 13:56:53 | [Doka.EntityFrameworkCore.Graph.Sqlite](https://www.nuget.org/packages/Doka.EntityFrameworkCore.Graph.Sqlite) | 10.0.0 | Dominic Kalkbrenner | SQLite integration for the shared typed EF Core graph execution. |
| 2026-12-15 13:57:33 | [Doka.EntityFrameworkCore.Graph.SqlServer](https://www.nuget.org/packages/Doka.EntityFrameworkCore.Graph.SqlServer) | 10.0.0 | Dominic Kalkbrenner | SQL Server integration for the shared typed EF Core graph execution. |
| 2026-12-15 13:59:01 | [Kiyote.Code](https://www.nuget.org/packages/Kiyote.Code) | 0.1.0 | Todd Lang | Libraries for AWS, buffers, data access, files, geometry, imaging, mathematics,… |
| 2026-12-15 14:03:48 | [Muonroi.SecurityTesting.Enterprise](https://www.nuget.org/packages/Muonroi.SecurityTesting.Enterprise) | 3.0.0 | Le Anh Phi | Commercial runtime security audit engine for Muonroi applications: 7-persona JW… |
| 2026-12-15 14:03:58 | [Muonroi.SecurityTesting](https://www.nuget.org/packages/Muonroi.SecurityTesting) | 3.0.0 | Le Anh Phi | Runtime API security anatomy scanner, static OWASP policy gate, 1-at-a-time val… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
