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

## Latest list — 2026-12-27 09:20 UTC

New packages created between 2026-12-27 08:22 UTC and 2026-12-27 09:20 UTC.

[Full CSV](data/new-nuget-packages-2026-12-27T09-20-34-657482Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-27 08:30:17 | [Hits.Common](https://www.nuget.org/packages/Hits.Common) | 0.0.19 | Hits.Common | 面向 .NET Standard 2.0 的通用帮助库，提供类型与数组转换、字节与位操作、大小端与字序、ASCII、BCD、报文校验、日期时间、工程量换算、数… |
| 2026-12-27 08:38:08 | [Mahta.Auditing.Abstractions](https://www.nuget.org/packages/Mahta.Auditing.Abstractions) | 10.0.0 | Mahta Authors | Marker interface for entities that track creation and modification information. |
| 2026-12-27 08:38:08 | [Mahta.Auditing.ChangeDataLog.Abstractions](https://www.nuget.org/packages/Mahta.Auditing.ChangeDataLog.Abstractions) | 10.0.0 | Mahta Authors | Shared contracts for recording entity and property changes. |
| 2026-12-27 08:38:09 | [Mahta.Auditing.EntityFrameworkCore](https://www.nuget.org/packages/Mahta.Auditing.EntityFrameworkCore) | 10.0.0 | Mahta Authors | EF Core shadow properties and interceptor for tracking who created or modified… |
| 2026-12-27 08:38:10 | [Mahta.Auditing.Hamster](https://www.nuget.org/packages/Mahta.Auditing.Hamster) | 10.0.0 | Mahta Authors | EF Core interceptor for capturing entity and property changes. |
| 2026-12-27 08:38:10 | [Mahta.Auditing.Sql](https://www.nuget.org/packages/Mahta.Auditing.Sql) | 10.0.0 | Mahta Authors | SQL Server storage for entity and property changes using Dapper. |
| 2026-12-27 08:38:11 | [Mahta.Caching.Abstractions](https://www.nuget.org/packages/Mahta.Caching.Abstractions) | 10.0.0 | Mahta Authors | Shared contract for synchronous and asynchronous cache operations. |
| 2026-12-27 08:38:12 | [Mahta.Caching.InMemory](https://www.nuget.org/packages/Mahta.Caching.InMemory) | 10.0.0 | Mahta Authors | In-memory caching for Mahta. |
| 2026-12-27 08:38:12 | [Mahta.Caching.Redis](https://www.nuget.org/packages/Mahta.Caching.Redis) | 10.0.0 | Mahta Authors | Distributed caching with Redis for Mahta. |
| 2026-12-27 08:38:13 | [Mahta.Caching.Sql](https://www.nuget.org/packages/Mahta.Caching.Sql) | 10.0.0 | Mahta Authors | Distributed caching with SQL Server for Mahta. |
| 2026-12-27 08:38:14 | [Mahta.DDD.Core.ApplicationServices](https://www.nuget.org/packages/Mahta.DDD.Core.ApplicationServices) | 10.0.0 | Mahta Authors | Mahta DDD Core application services: command, query and event dispatchers with… |
| 2026-12-27 08:38:15 | [Mahta.DDD.Core.Contracts](https://www.nuget.org/packages/Mahta.DDD.Core.Contracts) | 10.0.0 | Mahta Authors | Mahta DDD Core contracts: command, query and event dispatchers, handlers and re… |
| 2026-12-27 08:38:15 | [Mahta.DDD.Core.Domain](https://www.nuget.org/packages/Mahta.DDD.Core.Domain) | 10.0.0 | Mahta Authors | Mahta DDD domain building blocks: entities, aggregate roots, value objects and… |
| 2026-12-27 08:38:16 | [Mahta.DDD.Core.Domain.Toolkits](https://www.nuget.org/packages/Mahta.DDD.Core.Domain.Toolkits) | 10.0.0 | Mahta Authors | Reusable DDD value objects such as national identifiers, legal national IDs and… |
| 2026-12-27 08:38:17 | [Mahta.DDD.Core.RequestResponse](https://www.nuget.org/packages/Mahta.DDD.Core.RequestResponse) | 10.0.0 | Mahta Authors | Mahta DDD request and response contracts: commands, queries and application ser… |
| 2026-12-27 08:38:18 | [Mahta.DDD.Endpoints.Web](https://www.nuget.org/packages/Mahta.DDD.Endpoints.Web) | 10.0.0 | Mahta Authors | Mahta DDD Endpoints web package: base controller, API exception handler, model… |
| 2026-12-27 08:38:18 | [Mahta.DDD.Infrastructure.Data.Sql](https://www.nuget.org/packages/Mahta.DDD.Infrastructure.Data.Sql) | 10.0.0 | Mahta Authors | Base SQL data package for the Mahta DDD Infrastructure layer. |
| 2026-12-27 08:38:19 | [Mahta.DDD.Infrastructure.Data.Sql.Commands](https://www.nuget.org/packages/Mahta.DDD.Infrastructure.Data.Sql.Commands) | 10.0.0 | Mahta Authors | SQL command-side infrastructure for Mahta DDD with command DbContexts, optional… |
| 2026-12-27 08:38:20 | [Mahta.DDD.Infrastructure.Data.Sql.Queries](https://www.nuget.org/packages/Mahta.DDD.Infrastructure.Data.Sql.Queries) | 10.0.0 | Mahta Authors | SQL query-side infrastructure for the Mahta DDD layer: query DbContext, reposit… |
| 2026-12-27 08:38:21 | [Mahta.DependencyInjection](https://www.nuget.org/packages/Mahta.DependencyInjection) | 10.0.0 | Mahta Authors | Registers services by scanning assemblies for Mahta lifetime markers. |
| 2026-12-27 08:38:21 | [Mahta.DependencyInjection.Abstractions](https://www.nuget.org/packages/Mahta.DependencyInjection.Abstractions) | 10.0.0 | Mahta Authors | Lifetime markers for automatic dependency registration. |
| 2026-12-27 08:38:22 | [Mahta.Idempotency](https://www.nuget.org/packages/Mahta.Idempotency) | 10.0.0 | Mahta Authors | Retention settings and background cleanup for idempotency records. |
| 2026-12-27 08:38:23 | [Mahta.Idempotency.Abstractions](https://www.nuget.org/packages/Mahta.Idempotency.Abstractions) | 10.0.0 | Mahta Authors | Shared contracts for identifying retries and storing successful results. |
| 2026-12-27 08:38:23 | [Mahta.Idempotency.Sql](https://www.nuget.org/packages/Mahta.Idempotency.Sql) | 10.0.0 | Mahta Authors | SQL Server idempotency store and EF Core transaction interceptors. |
| 2026-12-27 08:38:24 | [Mahta.Mapping.Abstractions](https://www.nuget.org/packages/Mahta.Mapping.Abstractions) | 10.0.0 | Mahta Authors | Shared contract for mapping between object types. |
| 2026-12-27 08:38:25 | [Mahta.Mapping.Mapster](https://www.nuget.org/packages/Mahta.Mapping.Mapster) | 10.0.0 | Mahta Authors | Mahta object mapping using Mapster. |
| 2026-12-27 08:38:25 | [Mahta.Messaging](https://www.nuget.org/packages/Mahta.Messaging) | 10.0.0 | Mahta Authors | Standalone consumption and dispatch of events to registered handlers. |
| 2026-12-27 08:38:26 | [Mahta.Messaging.Abstractions](https://www.nuget.org/packages/Mahta.Messaging.Abstractions) | 10.0.0 | Mahta Authors | Message envelopes, bus contracts, event handlers and inbox storage contracts. |
| 2026-12-27 08:38:27 | [Mahta.Messaging.Inbox](https://www.nuget.org/packages/Mahta.Messaging.Inbox) | 10.0.0 | Mahta Authors | Tracks incoming messages and handles retries before acknowledging delivery. |
| 2026-12-27 08:38:27 | [Mahta.Messaging.Inbox.Sql](https://www.nuget.org/packages/Mahta.Messaging.Inbox.Sql) | 10.0.0 | Mahta Authors | SQL Server storage for incoming messages and retry state using Dapper. |
| 2026-12-27 08:38:28 | [Mahta.Messaging.Outbox.Abstractions](https://www.nuget.org/packages/Mahta.Messaging.Outbox.Abstractions) | 10.0.0 | Mahta Authors | Outbox records and the repository contract for publishing stored events. |
| 2026-12-27 08:38:29 | [Mahta.Messaging.Outbox.EntityFrameworkCore](https://www.nuget.org/packages/Mahta.Messaging.Outbox.EntityFrameworkCore) | 10.0.0 | Mahta Authors | Stages outgoing events with the changes saved by EF Core. |
| 2026-12-27 08:38:30 | [Mahta.Messaging.PollingPublisher](https://www.nuget.org/packages/Mahta.Messaging.PollingPublisher) | 10.0.0 | Mahta Authors | Publishes pending outbox events on a background interval. |
| 2026-12-27 08:38:30 | [Mahta.Messaging.PollingPublisher.Sql](https://www.nuget.org/packages/Mahta.Messaging.PollingPublisher.Sql) | 10.0.0 | Mahta Authors | SQL Server storage for querying and marking published outbox events using Dappe… |
| 2026-12-27 08:38:31 | [Mahta.Messaging.RabbitMQ](https://www.nuget.org/packages/Mahta.Messaging.RabbitMQ) | 10.0.0 | Mahta Authors | RabbitMQ transport for sending and receiving Mahta messages. |
| 2026-12-27 08:38:33 | [Mahta.Observability.Serilog](https://www.nuget.org/packages/Mahta.Observability.Serilog) | 10.0.0 | Mahta Authors | Serilog integration with application and user information for Mahta. |
| 2026-12-27 08:38:33 | [Mahta.OpenApi.Scalar](https://www.nuget.org/packages/Mahta.OpenApi.Scalar) | 10.0.0 | Mahta Authors | OpenAPI registration and Scalar API reference for ASP.NET Core applications. |
| 2026-12-27 08:38:34 | [Mahta.Security.Authentication](https://www.nuget.org/packages/Mahta.Security.Authentication) | 10.0.0 | Mahta Authors | JWT bearer authentication for Mahta APIs. |
| 2026-12-27 08:38:35 | [Mahta.Security.Authorization](https://www.nuget.org/packages/Mahta.Security.Authorization) | 10.0.0 | Mahta Authors | Request authorization and Access decision enforcement for Mahta APIs. |
| 2026-12-27 08:38:35 | [Mahta.Security.Authorization.Abstractions](https://www.nuget.org/packages/Mahta.Security.Authorization.Abstractions) | 10.0.0 | Mahta Authors | Mahta API authorization contracts for request DTOs and Access decision messages. |
| 2026-12-27 08:38:36 | [Mahta.Security.UserManagement](https://www.nuget.org/packages/Mahta.Security.UserManagement) | 10.0.0 | Mahta Authors | Current user information from ASP.NET Core claims. |
| 2026-12-27 08:38:37 | [Mahta.Security.UserManagement.Abstractions](https://www.nuget.org/packages/Mahta.Security.UserManagement.Abstractions) | 10.0.0 | Mahta Authors | Shared contract for accessing current user information. |
| 2026-12-27 08:38:38 | [Mahta.Serialization.Abstractions](https://www.nuget.org/packages/Mahta.Serialization.Abstractions) | 10.0.0 | Mahta Authors | Shared contract for JSON serialization. |
| 2026-12-27 08:38:38 | [Mahta.Serialization.Microsoft](https://www.nuget.org/packages/Mahta.Serialization.Microsoft) | 10.0.0 | Mahta Authors | Mahta JSON serialization using System.Text.Json. |
| 2026-12-27 08:38:39 | [Mahta.Serialization.NewtonSoft](https://www.nuget.org/packages/Mahta.Serialization.NewtonSoft) | 10.0.0 | Mahta Authors | Mahta JSON serialization using Newtonsoft.Json. |
| 2026-12-27 08:38:40 | [Mahta.Spreadsheets.Abstractions](https://www.nuget.org/packages/Mahta.Spreadsheets.Abstractions) | 10.0.0 | Mahta Authors | Shared contract for importing and exporting Excel spreadsheets. |
| 2026-12-27 08:38:41 | [Mahta.Spreadsheets.EPPlus](https://www.nuget.org/packages/Mahta.Spreadsheets.EPPlus) | 10.0.0 | Mahta Authors | Excel import and export with translated column headers using EPPlus. |
| 2026-12-27 08:38:41 | [Mahta.Translation.Abstractions](https://www.nuget.org/packages/Mahta.Translation.Abstractions) | 10.0.0 | Mahta Authors | Shared contract for translating text by culture. |
| 2026-12-27 08:38:42 | [Mahta.Translation.Parrot](https://www.nuget.org/packages/Mahta.Translation.Parrot) | 10.0.0 | Mahta Authors | Parrot translation provider for SQL Server. |
| 2026-12-27 08:38:43 | [Mahta.Utilities.Services](https://www.nuget.org/packages/Mahta.Utilities.Services) | 10.1.0 | Mahta Authors | MahtaServices and its dependency injection registration. |
| 2026-12-27 08:48:01 | [JoinRpg.Common.Postbox.Interfaces](https://www.nuget.org/packages/JoinRpg.Common.Postbox.Interfaces) | 2026.10.0 | Leonid Tsarev and Co | Contracts for sending email through Yandex Cloud Postbox: sender interface, mes… |
| 2026-12-27 08:48:17 | [JoinRpg.Common.Postbox](https://www.nuget.org/packages/JoinRpg.Common.Postbox) | 2026.10.0 | Leonid Tsarev and Co | Yandex Cloud Postbox email client: sends ready-made messages, classifies delive… |
| 2026-12-27 09:07:26 | [LocalIntelligence](https://www.nuget.org/packages/LocalIntelligence) | 0.1.0 | Local Intelligence | Local Intelligence Rust runtime for .NET |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
