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

## Latest list — 2026-12-07 22:20 UTC

New packages created between 2026-12-07 21:18 UTC and 2026-12-07 22:20 UTC.

[Full CSV](data/new-nuget-packages-2026-12-07T22-20-10-732702Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-07 21:22:12 | [Shazmodan.DepCheck](https://www.nuget.org/packages/Shazmodan.DepCheck) | 0.1.0 | William Bergqvist | Lists the NuGet packages and target frameworks of .NET solutions and flags the… |
| 2026-12-07 21:30:06 | [Taiverns.Worker](https://www.nuget.org/packages/Taiverns.Worker) | 0.1.0 | the tAIverns contributors | The worker (peon) of tAIverns: it takes AI jobs from the tAIverns it serves and… |
| 2026-12-07 21:30:07 | [Taiverns.Client](https://www.nuget.org/packages/Taiverns.Client) | 0.1.0 | the tAIverns contributors | Post AI jobs to a tAIvern, follow them and collect their results: the .NET clie… |
| 2026-12-07 21:31:00 | [DVO.UI.Core](https://www.nuget.org/packages/DVO.UI.Core) | 1.0.0 | Develoo Solutions | Package Description |
| 2026-12-07 21:37:56 | [DVO.UI.Bootstrap5](https://www.nuget.org/packages/DVO.UI.Bootstrap5) | 1.0.0 | Develoo Solutions | Package Description |
| 2026-12-07 21:38:16 | [FormuLang.NET.Extensions.Units](https://www.nuget.org/packages/FormuLang.NET.Extensions.Units) | 1.4.0 | Adrian Piznal | Units standard (units-1.0) of FormuLang.NET: numbers with units of measure, uni… |
| 2026-12-07 21:38:24 | [FormuLang.NET.Extensions.Algebra](https://www.nuget.org/packages/FormuLang.NET.Extensions.Algebra) | 1.4.0 | Adrian Piznal | Algebra standard (algebra-1.0) of FormuLang.NET: vectors and matrices as plain… |
| 2026-12-07 21:38:47 | [RA.Utilities.Yarp.EfSqlite](https://www.nuget.org/packages/RA.Utilities.Yarp.EfSqlite) | 10.0.0 | Redon Alla | Provides Entity Framework Core configuration for persisting YARP (Yet Another R… |
| 2026-12-07 21:39:02 | [DVO.UI.Alpine](https://www.nuget.org/packages/DVO.UI.Alpine) | 1.0.0 | Develoo Solutions | Package Description |
| 2026-12-07 21:39:44 | [DVO.UI.HTMX](https://www.nuget.org/packages/DVO.UI.HTMX) | 1.0.0 | Develoo Solutions | Package Description |
| 2026-12-07 21:41:09 | [DVO.UI.Mvc5](https://www.nuget.org/packages/DVO.UI.Mvc5) | 1.0.0 | Develoo Solutions | Package Description |
| 2026-12-07 21:56:26 | [Kuestenlogik.Bowire.Protocol.Akka.Streams](https://www.nuget.org/packages/Kuestenlogik.Bowire.Protocol.Akka.Streams) | 1.5.0 | Kuestenlogik | Akka.Streams views for the Bowire Akka.NET plugin: the running materialized str… |
| 2026-12-07 21:56:26 | [Kuestenlogik.Bowire.Protocol.Akka.Persistence](https://www.nuget.org/packages/Kuestenlogik.Bowire.Protocol.Akka.Persistence) | 1.5.0 | Kuestenlogik | Persistence inspector for the Bowire Akka.NET plugin: the persistence ids of a… |
| 2026-12-07 21:57:09 | [OpenAutoMapper.Sql.Postgres](https://www.nuget.org/packages/OpenAutoMapper.Sql.Postgres) | 1.2.0 | D. Ivahno | PostgreSQL provider for OpenAutoMapper.Sql: build-time SQL mapping for Npgsql w… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
