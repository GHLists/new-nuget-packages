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

## Latest list — 2026-12-14 01:22 UTC

New packages created between 2026-12-14 00:21 UTC and 2026-12-14 01:22 UTC.

[Full CSV](data/new-nuget-packages-2026-12-14T01-22-06-99222Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-14 00:28:22 | [OssBrewers.Prism.Flowline.Cache.Redis](https://www.nuget.org/packages/OssBrewers.Prism.Flowline.Cache.Redis) | 1.1.1 | OSS Brewers | Redis adapter for Prism.Flowline: the general cache, the Redis Streams event bu… |
| 2026-12-14 00:28:59 | [OssBrewers.Prism.Flowline.Stores.SqlServer](https://www.nuget.org/packages/OssBrewers.Prism.Flowline.Stores.SqlServer) | 1.1.1 | OSS Brewers | SQL Server implementations of the Prism.Flowline store contracts over EF Core:… |
| 2026-12-14 00:29:49 | [OssBrewers.Prism.Flowline.Messaging.RabbitMQ](https://www.nuget.org/packages/OssBrewers.Prism.Flowline.Messaging.RabbitMQ) | 1.1.1 | OSS Brewers | RabbitMQ adapter for Prism.Flowline: a topic-exchange workflow event broker for… |
| 2026-12-14 01:01:41 | [HelixForge.Testing](https://www.nuget.org/packages/HelixForge.Testing) | 0.10.0 | TekLot,HelixForge.Testing | Reusable in-memory transport, device, runtime, and instrument fakes for testing… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
