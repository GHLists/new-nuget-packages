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

## Latest list — 2026-12-31 18:19 UTC

New packages created between 2026-12-31 17:18 UTC and 2026-12-31 18:19 UTC.

[Full CSV](data/new-nuget-packages-2026-12-31T18-19-35-911968Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-31 17:20:58 | [EfCore.Boost.SqlServer](https://www.nuget.org/packages/EfCore.Boost.SqlServer) | 10.0.9 | Sveinn S. Erlendsson | EfCore.Boost.SqlServer supports SQL Server and Azure SQL only. It adds a Unit o… |
| 2026-12-31 17:22:09 | [EfCore.Boost.Postgres](https://www.nuget.org/packages/EfCore.Boost.Postgres) | 10.0.9 | Sveinn S. Erlendsson | EfCore.Boost.Postgres supports PostgreSQL only. It adds a Unit of Work, reposit… |
| 2026-12-31 17:23:01 | [EfCore.Boost.MySql](https://www.nuget.org/packages/EfCore.Boost.MySql) | 10.0.9 | Sveinn S. Erlendsson | EfCore.Boost.MySql supports MySQL only. It adds a Unit of Work, repositories, d… |
| 2026-12-31 17:29:08 | [PRI.Essentials.CodeAnalysis](https://www.nuget.org/packages/PRI.Essentials.CodeAnalysis) | 0.1.0 | Peter Ritchie | Common code for use with code analyzers and fixes. |
| 2026-12-31 17:35:31 | [Beskar.Cache.Server](https://www.nuget.org/packages/Beskar.Cache.Server) | 11.0.0 | Marvin Drude | High-concurrency binary cache server host over Beskar.Networking TCP, TLS, and… |
| 2026-12-31 17:35:32 | [Beskar.Cache.Engine](https://www.nuget.org/packages/Beskar.Cache.Engine) | 11.0.0 | Marvin Drude | High-concurrency sharded in-memory cache engine with SIEVE + P2C eviction, zero… |
| 2026-12-31 17:35:33 | [Beskar.Cache.Contracts](https://www.nuget.org/packages/Beskar.Cache.Contracts) | 11.0.0 | Marvin Drude | Lightweight zero-transport contracts, 22 inline .NET primitives, generic INumbe… |
| 2026-12-31 17:35:33 | [Beskar.Cache.Client](https://www.nuget.org/packages/Beskar.Cache.Client) | 11.0.0 | Marvin Drude | Multiplexed, adaptive hybrid pipelining binary cache client over Beskar.Network… |
| 2026-12-31 17:35:34 | [Beskar.Cache.Protocol](https://www.nuget.org/packages/Beskar.Cache.Protocol) | 11.0.0 | Marvin Drude | Zero-allocation binary wire protocol v1 framing and codecs for Beskar.Cache. |
| 2026-12-31 17:48:56 | [OwlDomain.SDL3.LowLevel](https://www.nuget.org/packages/OwlDomain.SDL3.LowLevel) | 0.1.0 | OwlDomain | A package providing low-level C# bindings for SDL3. |
| 2026-12-31 18:06:37 | [Jint.Localization](https://www.nuget.org/packages/Jint.Localization) | 4.20.0 | Sebastien Ros | Every language and the full history of every time zone for Jint, the Javascript… |
| 2026-12-31 18:10:39 | [CronScheduler.Storage.EntityFrameworkCore](https://www.nuget.org/packages/CronScheduler.Storage.EntityFrameworkCore) | 5.2.0 | kdcllc | Saves CronScheduler job options, schedule edits and pause state with Entity Fra… |
| 2026-12-31 18:10:41 | [CronScheduler.Storage.Sqlite](https://www.nuget.org/packages/CronScheduler.Storage.Sqlite) | 5.2.0 | kdcllc | SQLite options store for CronScheduler, built on CronScheduler.Storage.EntityFr… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
