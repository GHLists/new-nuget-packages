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

## Latest list — 2026-12-09 01:20 UTC

New packages created between 2026-12-09 00:21 UTC and 2026-12-09 01:20 UTC.

[Full CSV](data/new-nuget-packages-2026-12-09T01-20-55-330256Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-09 00:22:37 | [Tosoks67.TssUtils](https://www.nuget.org/packages/Tosoks67.TssUtils) | 1.0.1 | Tosoks67 | Provides many useful utilities like verifying methods, enum aliases etc. |
| 2026-12-09 00:33:13 | [ArielEspinoza.Cqrs](https://www.nuget.org/packages/ArielEspinoza.Cqrs) | 1.0.0 | Ariel Espinoza | Lightweight CQRS abstractions (ICommand, IQuery, handlers) and automatic depend… |
| 2026-12-09 00:33:13 | [ArielEspinoza.Cqrs.Behaviors](https://www.nuget.org/packages/ArielEspinoza.Cqrs.Behaviors) | 1.0.0 | Ariel Espinoza | Pipeline behaviors and decorators for cross-cutting concerns (logging, validati… |
| 2026-12-09 00:33:13 | [ArielEspinoza.Cqrs.Streaming](https://www.nuget.org/packages/ArielEspinoza.Cqrs.Streaming) | 1.0.0 | Ariel Espinoza | Streaming query abstractions and dependency injection registration for ArielEsp… |
| 2026-12-09 00:33:23 | [Dacier.Scheduler.Testing](https://www.nuget.org/packages/Dacier.Scheduler.Testing) | 1.10.3 | Dacier Technologies, Inc. | The Dacier.Scheduler.Testing package contains helpers for testing adapters. |
| 2026-12-09 00:50:01 | [Aster.Mediator](https://www.nuget.org/packages/Aster.Mediator) | 1.0.0 | ASTER contributors | In-process request/response, notifications and pipeline behaviors for .NET with… |
| 2026-12-09 00:50:02 | [Aster.Messaging.Persistence.EFCore](https://www.nuget.org/packages/Aster.Messaging.Persistence.EFCore) | 1.0.0 | ASTER contributors | EF Core integration for the ASTER transactional outbox and inbox: shared entity… |
| 2026-12-09 00:50:03 | [Aster.Messaging.HealthChecks](https://www.nuget.org/packages/Aster.Messaging.HealthChecks) | 1.0.0 | ASTER contributors | ASP.NET Core / Microsoft.Extensions.Diagnostics.HealthChecks readiness checks f… |
| 2026-12-09 00:50:03 | [Aster.Messaging.Persistence](https://www.nuget.org/packages/Aster.Messaging.Persistence) | 1.0.0 | ASTER contributors | Provider-neutral outbox dispatcher for ASTER Messaging: lease-based claim, back… |
| 2026-12-09 00:50:04 | [Aster.Messaging.Serialization.NewtonsoftJson](https://www.nuget.org/packages/Aster.Messaging.Serialization.NewtonsoftJson) | 1.0.0 | ASTER contributors | Optional Newtonsoft.Json message serializer adapter for ASTER Messaging: preser… |
| 2026-12-09 00:50:05 | [Aster.Messaging.Transport.Redis](https://www.nuget.org/packages/Aster.Messaging.Transport.Redis) | 1.0.0 | ASTER contributors | Redis Streams transport for ASTER Messaging (StackExchange.Redis): consumer gro… |
| 2026-12-09 00:50:06 | [Aster.Messaging.Transport.RabbitMQ](https://www.nuget.org/packages/Aster.Messaging.Transport.RabbitMQ) | 1.0.0 | ASTER contributors | RabbitMQ transport for ASTER Messaging (RabbitMQ.Client 7): publisher confirms,… |
| 2026-12-09 00:50:07 | [Aster.Messaging.Persistence.MongoDb](https://www.nuget.org/packages/Aster.Messaging.Persistence.MongoDb) | 1.0.0 | ASTER contributors | MongoDB persistence provider for the ASTER transactional outbox, inbox, and sag… |
| 2026-12-09 00:50:07 | [Aster.Messaging.Persistence.Dapper.SqlServer](https://www.nuget.org/packages/Aster.Messaging.Persistence.Dapper.SqlServer) | 1.0.0 | ASTER contributors | SQL Server Dapper store for the ASTER outbox, inbox and sagas: atomic enqueue,… |
| 2026-12-09 00:50:08 | [Aster.Messaging.Transport.Abstractions](https://www.nuget.org/packages/Aster.Messaging.Transport.Abstractions) | 1.0.0 | ASTER contributors | Transport provider contracts and capability model for ASTER Messaging. |
| 2026-12-09 00:50:09 | [Aster.Messaging.Persistence.Dapper.PostgreSql](https://www.nuget.org/packages/Aster.Messaging.Persistence.Dapper.PostgreSql) | 1.0.0 | ASTER contributors | PostgreSQL Dapper store for the ASTER outbox, inbox and sagas: atomic enqueue,… |
| 2026-12-09 00:50:10 | [Aster.Mapping](https://www.nuget.org/packages/Aster.Mapping) | 1.0.0 | ASTER contributors | Convention-based and explicit object mapping with startup validation and compil… |
| 2026-12-09 00:50:10 | [Aster.Messaging.Abstractions](https://www.nuget.org/packages/Aster.Messaging.Abstractions) | 1.0.0 | ASTER contributors | Transport-neutral message contracts, envelope, consumer and publish/send abstra… |
| 2026-12-09 00:50:11 | [Aster.Messaging.Transport.Kafka](https://www.nuget.org/packages/Aster.Messaging.Transport.Kafka) | 1.0.0 | ASTER contributors | Apache Kafka transport for ASTER Messaging (Confluent.Kafka): at-least-once del… |
| 2026-12-09 00:50:12 | [Aster.Messaging.Transport.InMemory](https://www.nuget.org/packages/Aster.Messaging.Transport.InMemory) | 1.0.0 | ASTER contributors | Deterministic, non-durable in-memory transport for ASTER Messaging tests and lo… |
| 2026-12-09 00:50:13 | [Aster.Messaging.Persistence.Abstractions](https://www.nuget.org/packages/Aster.Messaging.Persistence.Abstractions) | 1.0.0 | ASTER contributors | Outbox/inbox store contracts and persistence models for ASTER Messaging. |
| 2026-12-09 00:50:14 | [Aster.Messaging.Persistence.Dapper](https://www.nuget.org/packages/Aster.Messaging.Persistence.Dapper) | 1.0.0 | ASTER contributors | Lightweight Dapper persistence core for ASTER Messaging: shared outbox publishe… |
| 2026-12-09 00:50:14 | [Aster.Mapping.SourceGenerator](https://www.nuget.org/packages/Aster.Mapping.SourceGenerator) | 1.0.0 | ASTER contributors | Roslyn incremental source generator for ASTER Mapping compile-time partial mapp… |
| 2026-12-09 00:50:15 | [Aster.Messaging.Persistence.SqlServer](https://www.nuget.org/packages/Aster.Messaging.Persistence.SqlServer) | 1.0.0 | ASTER contributors | SQL Server store for the ASTER outbox/inbox: messaging schema migrations, atomi… |
| 2026-12-09 00:50:16 | [Aster.Messaging.OpenTelemetry](https://www.nuget.org/packages/Aster.Messaging.OpenTelemetry) | 1.0.0 | ASTER contributors | OpenTelemetry TracerProviderBuilder and MeterProviderBuilder extensions for AST… |
| 2026-12-09 00:50:16 | [Aster.Mediator.SourceGenerator](https://www.nuget.org/packages/Aster.Mediator.SourceGenerator) | 1.0.0 | ASTER contributors | Roslyn incremental source generator for ASTER Mediator handler discovery and di… |
| 2026-12-09 00:50:17 | [Aster.Messaging](https://www.nuget.org/packages/Aster.Messaging) | 1.0.0 | ASTER contributors | ASTER Messaging runtime: named transport registry, endpoint topology, consumer… |
| 2026-12-09 00:50:18 | [Aster.Messaging.Persistence.PostgreSql](https://www.nuget.org/packages/Aster.Messaging.Persistence.PostgreSql) | 1.0.0 | ASTER contributors | PostgreSQL store for the ASTER outbox/inbox/sagas: messaging schema migrations,… |
| 2026-12-09 00:51:42 | [Motus.Testing.MSTest.v4](https://www.nuget.org/packages/Motus.Testing.MSTest.v4) | 1.2.0 | Datafication | MSTest 4 integration for Motus browser automation. Provides a base test class w… |
| 2026-12-09 00:59:20 | [Universal.GenerativeAI.Formats.Gguf](https://www.nuget.org/packages/Universal.GenerativeAI.Formats.Gguf) | 1.0.0 | Andrew Ong | Class library for reading, writing, editing and managing GGUF files and shards. |
| 2026-12-09 01:11:32 | [Glossa](https://www.nuget.org/packages/Glossa) | 1.0.0 | sensboston | A small, fast, fully managed language identification library for .NET. No depen… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
