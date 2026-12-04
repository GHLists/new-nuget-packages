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

## Latest list — 2026-12-04 20:19 UTC

New packages created between 2026-12-04 19:21 UTC and 2026-12-04 20:19 UTC.

[Full CSV](data/new-nuget-packages-2026-12-04T20-19-48-218157Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-04 19:25:51 | [StarlingBalancer](https://www.nuget.org/packages/StarlingBalancer) | 1.0.0 | Elysium Coding | Infrastructure-agnostic selection engine for .NET workloads. |
| 2026-12-04 19:26:06 | [StarlingBalancer.CrowCast](https://www.nuget.org/packages/StarlingBalancer.CrowCast) | 1.0.0 | Elysium Coding | CrowCast invalidation adapters for dynamic Starling candidate sets. |
| 2026-12-04 19:26:21 | [StarlingBalancer.DependencyInjection](https://www.nuget.org/packages/StarlingBalancer.DependencyInjection) | 1.0.0 | Elysium Coding | Microsoft.Extensions.DependencyInjection integration for Starling profiles and… |
| 2026-12-04 19:26:35 | [StarlingBalancer.PangoLease](https://www.nuget.org/packages/StarlingBalancer.PangoLease) | 1.0.0 | Elysium Coding | Distributed candidate-capacity reservations for Starling through PangoLease. |
| 2026-12-04 19:26:48 | [StarlingBalancer.Redis](https://www.nuget.org/packages/StarlingBalancer.Redis) | 1.0.0 | Elysium Coding | Redis-backed distributed selection state for Starling. |
| 2026-12-04 19:27:01 | [StarlingBalancer.Retries](https://www.nuget.org/packages/StarlingBalancer.Retries) | 1.0.0 | Elysium Coding | Durable, profile-scoped retry orchestration for Starling workloads. |
| 2026-12-04 19:27:13 | [StarlingBalancer.Retries.CrowCast](https://www.nuget.org/packages/StarlingBalancer.Retries.CrowCast) | 1.0.0 | Elysium Coding | CrowCast wake notifications for distributed Starling retry workers. |
| 2026-12-04 19:27:28 | [StarlingBalancer.Retries.PangoLease](https://www.nuget.org/packages/StarlingBalancer.Retries.PangoLease) | 1.0.0 | Elysium Coding | PangoLease-backed capacity reservations for Starling retry execution. |
| 2026-12-04 19:27:41 | [StarlingBalancer.Retries.Redis](https://www.nuget.org/packages/StarlingBalancer.Retries.Redis) | 1.0.0 | Elysium Coding | Redis-backed durable retry storage for Starling. |
| 2026-12-04 19:56:05 | [Mansio.Providers.S3](https://www.nuget.org/packages/Mansio.Providers.S3) | 0.2.0-preview | Mansio contributors | Amazon S3, Cloudflare R2, and MinIO storage provider for Mansio. |
| 2026-12-04 19:56:09 | [Mansio.Providers.Local](https://www.nuget.org/packages/Mansio.Providers.Local) | 0.2.0-preview | Mansio contributors | Local filesystem storage provider for Mansio. |
| 2026-12-04 19:56:12 | [Mansio.Endpoints](https://www.nuget.org/packages/Mansio.Endpoints) | 0.2.0-preview | Mansio contributors | ASP.NET Core Minimal API streaming endpoints for Mansio. |
| 2026-12-04 19:56:16 | [Mansio.Core](https://www.nuget.org/packages/Mansio.Core) | 0.2.0-preview | Mansio contributors | Mansio core: storage pipeline, abstractions, services and in-memory provider. |
| 2026-12-04 19:56:20 | [Mansio.Metadata.EntityFrameworkCore](https://www.nuget.org/packages/Mansio.Metadata.EntityFrameworkCore) | 0.2.0-preview | Mansio contributors | Entity Framework Core metadata persistence and audit store for Mansio. |
| 2026-12-04 19:59:26 | [AWSSDK.PartnerCentralAnalytics](https://www.nuget.org/packages/AWSSDK.PartnerCentralAnalytics) | 4.1.0 | Amazon Web Services | The Amazon Web Services SDK for .NET - Partner Central Analytics API |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
