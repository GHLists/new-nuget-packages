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

## Latest list — 2026-12-28 18:22 UTC

New packages created between 2026-12-28 17:22 UTC and 2026-12-28 18:22 UTC.

[Full CSV](data/new-nuget-packages-2026-12-28T18-22-06-262507Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-28 17:37:35 | [Crumpled.VerifyOwnership.Dns.Abstractions](https://www.nuget.org/packages/Crumpled.VerifyOwnership.Dns.Abstractions) | 1.0.0 | Crumpled Dog | The interface a DNS provider implements to work with Crumpled.VerifyOwnership. |
| 2026-12-28 17:42:32 | [Crumpled.VerifyOwnership.Dns.Cloudflare](https://www.nuget.org/packages/Crumpled.VerifyOwnership.Dns.Cloudflare) | 1.0.0 | Crumpled Dog | Cloudflare DNS provider for Crumpled.VerifyOwnership: add and remove Google and… |
| 2026-12-28 17:47:51 | [EventStoreCore.Sqlite](https://www.nuget.org/packages/EventStoreCore.Sqlite) | 1.1.0 | Edvard Jinder | SQLite EF Core persistence configuration for EventStoreCore. |
| 2026-12-28 17:47:52 | [EventStoreCore.TickerQ](https://www.nuget.org/packages/EventStoreCore.TickerQ) | 1.1.0 | Edvard Jinder | TickerQ-backed durable scheduler integration for EventStoreCore subscriptions. |
| 2026-12-28 17:47:53 | [EventStoreCore.Quartz](https://www.nuget.org/packages/EventStoreCore.Quartz) | 1.1.0 | Edvard Jinder | Quartz-backed durable scheduler integration for EventStoreCore subscriptions. |
| 2026-12-28 17:47:53 | [EventStoreCore.Scheduling](https://www.nuget.org/packages/EventStoreCore.Scheduling) | 1.1.0 | Edvard Jinder | Shared scheduling abstractions for EventStoreCore scheduler integrations. |
| 2026-12-28 17:47:54 | [EventStoreCore.Hangfire](https://www.nuget.org/packages/EventStoreCore.Hangfire) | 1.1.0 | Edvard Jinder | Hangfire-backed durable scheduler integration for EventStoreCore subscriptions. |
| 2026-12-28 17:49:28 | [Basix.Numerics](https://www.nuget.org/packages/Basix.Numerics) | 0.2.0-beta | kkatou7209 | Package Description |
| 2026-12-28 17:52:15 | [Conseal](https://www.nuget.org/packages/Conseal) | 0.11.1 | consealdev | Encrypted sync backend for ASP.NET Core: the sync and circle routes of the Cons… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
