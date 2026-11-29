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

## Latest list — 2026-11-29 12:21 UTC

New packages created between 2026-11-29 11:20 UTC and 2026-11-29 12:21 UTC.

[Full CSV](data/new-nuget-packages-2026-11-29T12-21-05-747667Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-11-29 11:23:12 | [TeaSuite.MapReduce](https://www.nuget.org/packages/TeaSuite.MapReduce) | 0.0.1 | rokeller | Package Description |
| 2026-11-29 11:36:20 | [Canducci.SelectList](https://www.nuget.org/packages/Canducci.SelectList) | 1.0.0 | Fulvio Canducci | Package Description |
| 2026-11-29 11:46:18 | [PocketCsvReader.Parquet](https://www.nuget.org/packages/PocketCsvReader.Parquet) | 2.99.0 | Cédric L. Charlier | Read flat Apache Parquet files through an ADO.NET data reader. |
| 2026-11-29 11:48:24 | [squirix](https://www.nuget.org/packages/squirix) | 0.2.0 | Squirix Team | Distributed cache client SDK for .NET 10. Typed ICache<T> API, binary TLS conne… |
| 2026-11-29 11:48:32 | [squirix.extensions.caching](https://www.nuget.org/packages/squirix.extensions.caching) | 0.2.0 | Squirix Team | Squirix provider for Microsoft.Extensions.Caching.Distributed.IDistributedCache. |
| 2026-11-29 11:48:34 | [squirix.server](https://www.nuget.org/packages/squirix.server) | 0.2.0 | Squirix Team | Server runtime for Squirix — consistent-hash routing, durable journal, snapshot… |
| 2026-11-29 11:48:46 | [squirix.server.tool](https://www.nuget.org/packages/squirix.server.tool) | 0.2.0 | Squirix Team | Standalone squirix-server CLI and process host for deploying Squirix.Server nod… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
