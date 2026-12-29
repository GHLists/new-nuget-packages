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

## Latest list — 2026-12-29 02:18 UTC

New packages created between 2026-12-29 01:19 UTC and 2026-12-29 02:18 UTC.

[Full CSV](data/new-nuget-packages-2026-12-29T02-18-51-064897Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-29 01:24:48 | [cffrm.net.Extras.RestClient](https://www.nuget.org/packages/cffrm.net.Extras.RestClient) | 2.1.0 | frm.Extras.RestClient | 2.1.0 重构移植 restApiClient.ext 至 cffrm.net.Extras.RestClient：对齐 net8.0/net9.0/net… |
| 2026-12-29 01:26:44 | [OmniBuf.Unity.SourceGenerator](https://www.nuget.org/packages/OmniBuf.Unity.SourceGenerator) | 0.1.0 | OmniBuf Contributors | Roslyn incremental source generator for OmniBuf Unity [OmniBufMessage] partial… |
| 2026-12-29 01:26:45 | [OmniBuf.Unity.Core](https://www.nuget.org/packages/OmniBuf.Unity.Core) | 0.1.0 | OmniBuf Contributors | Zero-dependency, IL2CPP and AOT-safe OmniBuf binary serialization runtime for U… |
| 2026-12-29 01:38:37 | [Postgres.Tools.Net](https://www.nuget.org/packages/Postgres.Tools.Net) | 1.0.0-beta02 | Jeremy Morren | Backup and restore PostgreSQL databases: runs pg_dump and pg_restore of the rig… |
| 2026-12-29 01:41:52 | [ShirabeNetwork.Kanade](https://www.nuget.org/packages/ShirabeNetwork.Kanade) | 0.4.0-beta | ShirabeNetwork | A kanade client inside of your program. Experimental. |
| 2026-12-29 01:43:55 | [Pipewright](https://www.nuget.org/packages/Pipewright) | 0.1.0-alpha | Pipewright contributors | Free and open source mediator for .NET: requests, notifications, streams and pi… |
| 2026-12-29 02:12:06 | [Lpdf](https://www.nuget.org/packages/Lpdf) | 0.41.0 | lpdf.io | Lpdf C# SDK: render PDF documents from XML or from code. With data binding, PDF… |
| 2026-12-29 02:12:59 | [EricksonLopez.Messaging.Idempotency](https://www.nuget.org/packages/EricksonLopez.Messaging.Idempotency) | 3.0.0 | Erickson Lopez | Distributed idempotency and deduplication bridge for EricksonLopez.Messaging ec… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
