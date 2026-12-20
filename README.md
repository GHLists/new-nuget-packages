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

## Latest list — 2026-12-20 06:19 UTC

New packages created between 2026-12-20 05:18 UTC and 2026-12-20 06:19 UTC.

[Full CSV](data/new-nuget-packages-2026-12-20T06-19-10-359373Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-20 05:21:54 | [Hmz.Core.Postgres](https://www.nuget.org/packages/Hmz.Core.Postgres) | 0.1.0 | Hmz | PostgreSQL EF Core 10 / Npgsql 10 extensions for Hmz backends: declarative PART… |
| 2026-12-20 05:36:38 | [LiveSet](https://www.nuget.org/packages/LiveSet) | 0.0.1 | Slava Knyazev | Reactive, query-driven client tables for .NET in the spirit of TanStack DB: syn… |
| 2026-12-20 05:36:39 | [LiveSet.Blazor](https://www.nuget.org/packages/LiveSet.Blazor) | 0.0.1 | Slava Knyazev | Blazor integration for LiveSet: UseLiveQuery/UseLiveValue hooks, glitch-free re… |
| 2026-12-20 05:36:40 | [LiveSet.Fetch](https://www.nuget.org/packages/LiveSet.Fetch) | 0.0.1 | Slava Knyazev | Pull connector for LiveSet: snapshots from an async delegate, polling, and refe… |
| 2026-12-20 05:36:40 | [ElectricSql.AspNetCore](https://www.nuget.org/packages/ElectricSql.AspNetCore) | 0.0.1 | Slava Knyazev | ASP.NET Core shape proxy for ElectricSQL: serves an allow-list of server-define… |
| 2026-12-20 05:36:41 | [ElectricSql](https://www.nuget.org/packages/ElectricSql) | 0.0.1 | Slava Knyazev | .NET client for the ElectricSQL HTTP sync API: shape streams, materialized shap… |
| 2026-12-20 05:36:42 | [LiveSet.BrowserStorage](https://www.nuget.org/packages/LiveSet.BrowserStorage) | 0.0.1 | Slava Knyazev | Browser-storage connector for LiveSet: local tables persisted to localStorage,… |
| 2026-12-20 05:36:43 | [LiveSet.ElectricSql](https://www.nuget.org/packages/LiveSet.ElectricSql) | 0.0.1 | Slava Knyazev | ElectricSQL connector for LiveSet: shapes as synced collections, txid fences fo… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
