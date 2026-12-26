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

## Latest list — 2026-12-26 12:21 UTC

New packages created between 2026-12-26 11:21 UTC and 2026-12-26 12:21 UTC.

[Full CSV](data/new-nuget-packages-2026-12-26T12-21-12-799521Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-26 11:41:30 | [ArchUnit](https://www.nuget.org/packages/ArchUnit) | 3.0.0 | Robey Beswick,ArchUnit.NET co… | Architecture tests for C# source: file dependencies, layers, slices, graphs, an… |
| 2026-12-26 11:43:08 | [Osfx.Ai.Contracts](https://www.nuget.org/packages/Osfx.Ai.Contracts) | 0.7.2-preview | iosama | Osfx AI contracts: budgets and availability other modules may use without refer… |
| 2026-12-26 11:43:12 | [Osfx.Cache.Hosting](https://www.nuget.org/packages/Osfx.Cache.Hosting) | 0.7.2-preview | iosama | Osfx cache Aspire AppHost resources: Valkey for the shared HybridCache level. |
| 2026-12-26 11:43:16 | [Osfx.Files.Hosting](https://www.nuget.org/packages/Osfx.Files.Hosting) | 0.7.2-preview | iosama | Osfx files Aspire AppHost resources: SeaweedFS with an S3 interface for local d… |
| 2026-12-26 11:43:17 | [Osfx.Identity.Contracts](https://www.nuget.org/packages/Osfx.Identity.Contracts) | 0.7.2-preview | iosama | Osfx identity contracts: user types and helpers other modules may use without r… |
| 2026-12-26 11:43:18 | [Osfx.Jobs](https://www.nuget.org/packages/Osfx.Jobs) | 0.7.2-preview | iosama | Osfx jobs: scheduled (cron) and recurring work, once across instances. |
| 2026-12-26 11:43:20 | [Osfx.Mail.Hosting](https://www.nuget.org/packages/Osfx.Mail.Hosting) | 0.7.2-preview | iosama | Osfx mail Aspire AppHost resources: Mailpit for local SMTP and a web inbox. |
| 2026-12-26 11:43:23 | [Osfx.Messaging.Contracts](https://www.nuget.org/packages/Osfx.Messaging.Contracts) | 0.7.2-preview | iosama | Osfx messaging contracts: types other modules may use without referencing the M… |
| 2026-12-26 11:43:26 | [Osfx.Search.Contracts](https://www.nuget.org/packages/Osfx.Search.Contracts) | 0.7.2-preview | iosama | Osfx search contracts: types other packages may use without referencing the Sea… |
| 2026-12-26 11:43:29 | [Osfx.Tenancy.Contracts](https://www.nuget.org/packages/Osfx.Tenancy.Contracts) | 0.7.2-preview | iosama | Osfx tenancy contracts: tenant types and principals other modules may use witho… |
| 2026-12-26 11:43:32 | [Osfx.Workflows](https://www.nuget.org/packages/Osfx.Workflows) | 0.7.2-preview | iosama | Osfx workflows: long-running Wolverine sagas with optimistic concurrency. |
| 2026-12-26 11:53:42 | [Homeostat.ServiceBus](https://www.nuget.org/packages/Homeostat.ServiceBus) | 1.0.0 | Francesco Del Re | Azure Service Bus for Homeostat: queue and subscription depth and dead letters… |
| 2026-12-26 11:53:42 | [Homeostat.Kafka](https://www.nuget.org/packages/Homeostat.Kafka) | 1.0.0 | Francesco Del Re | Apache Kafka for Homeostat: consumer lag as a signal, from the client statistic… |
| 2026-12-26 11:53:42 | [Homeostat](https://www.nuget.org/packages/Homeostat) | 1.0.0 | Francesco Del Re | Self-healing for .NET applications: turn health checks, metrics and probes into… |
| 2026-12-26 11:53:43 | [Homeostat.Kubernetes](https://www.nuget.org/packages/Homeostat.Kubernetes) | 1.0.0 | Francesco Del Re | Kubernetes actions for Homeostat: restart the application's own pod, rollout re… |
| 2026-12-26 11:53:43 | [Homeostat.AspNetCore](https://www.nuget.org/packages/Homeostat.AspNetCore) | 1.0.0 | Francesco Del Re | ASP.NET Core endpoints for Homeostat: status and control endpoints, an embedded… |
| 2026-12-26 11:53:44 | [Homeostat.Templates](https://www.nuget.org/packages/Homeostat.Templates) | 1.0.0 | Francesco Del Re | dotnet new templates for Homeostat: an ASP.NET Core API (homeostat-webapi) and… |
| 2026-12-26 11:53:44 | [Homeostat.Testing](https://www.nuget.org/packages/Homeostat.Testing) | 1.0.0 | Francesco Del Re | Test helpers for Homeostat: an in-memory host with simulated time, run results… |
| 2026-12-26 11:53:45 | [Homeostat.RabbitMQ](https://www.nuget.org/packages/Homeostat.RabbitMQ) | 1.0.0 | Francesco Del Re | RabbitMQ for Homeostat: queue depth, consumers and dead letters as signals, and… |
| 2026-12-26 11:53:45 | [Homeostat.MongoDB](https://www.nuget.org/packages/Homeostat.MongoDB) | 1.0.0 | Francesco Del Re | MongoDB for Homeostat: ping latency, primary availability, connection pool time… |
| 2026-12-26 11:53:45 | [Homeostat.Http](https://www.nuget.org/packages/Homeostat.Http) | 1.0.0 | Francesco Del Re | HTTP for Homeostat: the failure ratio and latency of IHttpClientFactory clients… |
| 2026-12-26 11:53:46 | [Homeostat.Artemis](https://www.nuget.org/packages/Homeostat.Artemis) | 1.0.0 | Francesco Del Re | Apache ActiveMQ Artemis for Homeostat: queue depth, consumers and dead letters… |
| 2026-12-26 11:53:46 | [Homeostat.Cli](https://www.nuget.org/packages/Homeostat.Cli) | 1.0.0 | Francesco Del Re | Command-line tool for Homeostat: read the status, coverage and condition histor… |
| 2026-12-26 11:53:46 | [Homeostat.Polly](https://www.nuget.org/packages/Homeostat.Polly) | 1.0.0 | Francesco Del Re | Polly v8 integration for Homeostat: circuit breaker state as signals, manual ci… |
| 2026-12-26 11:53:47 | [Homeostat.HealthChecks](https://www.nuget.org/packages/Homeostat.HealthChecks) | 1.0.0 | Francesco Del Re | Health checks for Homeostat: ASP.NET Core and Microsoft.Extensions health check… |
| 2026-12-26 11:53:47 | [Homeostat.Redis](https://www.nuget.org/packages/Homeostat.Redis) | 1.0.0 | Francesco Del Re | Redis store and coordinator for Homeostat: cooldowns, budget and history shared… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
