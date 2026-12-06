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

## Latest list — 2026-12-06 01:21 UTC

New packages created between 2026-12-06 00:20 UTC and 2026-12-06 01:21 UTC.

[Full CSV](data/new-nuget-packages-2026-12-06T01-21-15-443582Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-06 00:24:33 | [FahdCloud.Realtime](https://www.nuget.org/packages/FahdCloud.Realtime) | 10.0.1 | Fahd Cloud | Contracts and ASP.NET Core SignalR server for FahdCloud realtime messaging. |
| 2026-12-06 00:24:35 | [FahdCloud.Realtime.Redis](https://www.nuget.org/packages/FahdCloud.Realtime.Redis) | 10.0.1 | Fahd Cloud | Redis-backed client and pending-message stores for FahdCloud.Realtime. |
| 2026-12-06 00:29:15 | [Devlead.Rex.Client](https://www.nuget.org/packages/Devlead.Rex.Client) | 2026.12.6.5 | devlead | .NET client for Rex: open panes, tabs and layouts, copy files, forward ports an… |
| 2026-12-06 00:29:18 | [Devlead.Rex.Client.Testing](https://www.nuget.org/packages/Devlead.Rex.Client.Testing) | 2026.12.6.5 | devlead | In-memory Rex server and client fakes, for testing apps built on Devlead.Rex.Cl… |
| 2026-12-06 00:54:09 | [Dloizides.InternalRoutes.AspNetCore](https://www.nuget.org/packages/Dloizides.InternalRoutes.AspNetCore) | 1.0.1 | DLoizides | ASP.NET Core middleware that answers 404 to /internal paths reached through a c… |
| 2026-12-06 01:11:57 | [Wiaoj.Abstractions](https://www.nuget.org/packages/Wiaoj.Abstractions) | 0.5.1-alpha | wiaoj | A foundational library providing standardized, type-safe interfaces for common… |
| 2026-12-06 01:12:00 | [Wiaoj.Serialization.MemoryPack](https://www.nuget.org/packages/Wiaoj.Serialization.MemoryPack) | 0.5.1-alpha | wiaoj | MemoryPack implementation for Wiaoj Serialization: compact binary for data exch… |
| 2026-12-06 01:12:02 | [Wiaoj.DistributedCounter](https://www.nuget.org/packages/Wiaoj.DistributedCounter) | 0.5.1-alpha | wiaoj | Configurable counter services with in-memory support. |
| 2026-12-06 01:12:05 | [Wiaoj.Idempotency](https://www.nuget.org/packages/Wiaoj.Idempotency) | 0.5.1-alpha | wiaoj | Idempotent execution and in-memory storage for repeatable requests. |
| 2026-12-06 01:12:08 | [Wiaoj.Identifiers](https://www.nuget.org/packages/Wiaoj.Identifiers) | 0.5.1-alpha | wiaoj | Typed identifiers and codecs for application and domain models. |
| 2026-12-06 01:12:12 | [Wiaoj.Primitives](https://www.nuget.org/packages/Wiaoj.Primitives) | 0.5.1-alpha | wiaoj | A set of high-performance, zero-allocation, and secure primitive types (Secret,… |
| 2026-12-06 01:12:15 | [Wiaoj.DistributedCounter.Redis](https://www.nuget.org/packages/Wiaoj.DistributedCounter.Redis) | 0.5.1-alpha | wiaoj | Redis-backed distributed counters for Wiaoj.DistributedCounter. |
| 2026-12-06 01:12:19 | [Wiaoj.Results.AspNetCore](https://www.nuget.org/packages/Wiaoj.Results.AspNetCore) | 0.5.1-alpha | wiaoj | A high-performance, zero-dependency implementation of the Result Pattern for .N… |
| 2026-12-06 01:12:25 | [Wiaoj.Pagination.EntityFrameworkCore](https://www.nuget.org/packages/Wiaoj.Pagination.EntityFrameworkCore) | 0.5.1-alpha | wiaoj | Entity Framework Core integration for Wiaoj pagination. |
| 2026-12-06 01:12:28 | [Wiaoj.Ddd.EntityFrameworkCore](https://www.nuget.org/packages/Wiaoj.Ddd.EntityFrameworkCore) | 0.5.1-alpha | wiaoj | EF Core integration for Wiaoj DDD, providing Transactional Outbox, Audit Loggin… |
| 2026-12-06 01:12:31 | [Wiaoj.Pagination.Client](https://www.nuget.org/packages/Wiaoj.Pagination.Client) | 0.5.1-alpha | wiaoj | Streaming JSON pagination for HttpClient using RFC 8288 Link headers. |
| 2026-12-06 01:12:35 | [Wiaoj.Idempotency.Abstractions](https://www.nuget.org/packages/Wiaoj.Idempotency.Abstractions) | 0.5.1-alpha | wiaoj | Contracts for idempotent execution and result storage. |
| 2026-12-06 01:12:38 | [Wiaoj.Results](https://www.nuget.org/packages/Wiaoj.Results) | 0.5.1-alpha | wiaoj | A high-performance, zero-dependency implementation of the Result Pattern for .N… |
| 2026-12-06 01:12:41 | [Wiaoj.DistributedCounter.Abstractions](https://www.nuget.org/packages/Wiaoj.DistributedCounter.Abstractions) | 0.5.1-alpha | wiaoj | Contracts for atomic distributed counters and counter factories. |
| 2026-12-06 01:12:50 | [Wiaoj.Serialization.Abstractions](https://www.nuget.org/packages/Wiaoj.Serialization.Abstractions) | 0.5.1-alpha | wiaoj | Core interfaces and abstractions for the Wiaoj Serialization library. |
| 2026-12-06 01:12:53 | [Wiaoj.Pagination.OpenApi](https://www.nuget.org/packages/Wiaoj.Pagination.OpenApi) | 0.5.1-alpha | wiaoj | OpenAPI integration for Wiaoj pagination contracts. |
| 2026-12-06 01:12:57 | [Wiaoj.Serialization.Security](https://www.nuget.org/packages/Wiaoj.Serialization.Security) | 0.5.1-alpha | wiaoj | Encrypts what a Wiaoj serializer writes with a Wiaoj.Security key ring: authent… |
| 2026-12-06 01:13:00 | [Wiaoj.Identifiers.EntityFrameworkCore](https://www.nuget.org/packages/Wiaoj.Identifiers.EntityFrameworkCore) | 0.5.1-alpha | wiaoj | Entity Framework Core integration for typed identifiers. |
| 2026-12-06 01:13:03 | [Wiaoj.Extensions.DependencyInjection](https://www.nuget.org/packages/Wiaoj.Extensions.DependencyInjection) | 0.5.1-alpha | wiaoj | Advanced Dependency Injection extensions for .NET, featuring a robust Decorator… |
| 2026-12-06 01:13:07 | [Wiaoj.Querying.OpenApi](https://www.nuget.org/packages/Wiaoj.Querying.OpenApi) | 0.5.1-alpha | wiaoj | OpenAPI integration for Wiaoj queries. |
| 2026-12-06 01:13:10 | [Wiaoj.Querying.Abstractions](https://www.nuget.org/packages/Wiaoj.Querying.Abstractions) | 0.5.1-alpha | wiaoj | Contracts for query definitions and their application. |
| 2026-12-06 01:13:13 | [Wiaoj.Serialization.MessagePack](https://www.nuget.org/packages/Wiaoj.Serialization.MessagePack) | 0.5.1-alpha | wiaoj | Efficient binary MessagePack implementation for Wiaoj Serialization with compre… |
| 2026-12-06 01:13:16 | [Wiaoj.Ddd.Abstractions](https://www.nuget.org/packages/Wiaoj.Ddd.Abstractions) | 0.5.1-alpha | wiaoj | Core abstractions for Domain-Driven Design (Entity, Aggregate Root, Domain Even… |
| 2026-12-06 01:13:19 | [Wiaoj.Serialization.DependencyInjection](https://www.nuget.org/packages/Wiaoj.Serialization.DependencyInjection) | 0.5.1-alpha | wiaoj | ASP.NET Core dependency injection integration for Wiaoj Serialization. |
| 2026-12-06 01:13:22 | [Wiaoj.RateLimiting](https://www.nuget.org/packages/Wiaoj.RateLimiting) | 0.5.1-alpha | wiaoj | Application rate limiting strategies and registration. |
| 2026-12-06 01:13:25 | [Wiaoj.Resilience](https://www.nuget.org/packages/Wiaoj.Resilience) | 0.5.1-alpha | wiaoj | Retry strategies, composite pipelines, timeouts, and distributed circuit breake… |
| 2026-12-06 01:13:28 | [Wiaoj.Security.DependencyInjection](https://www.nuget.org/packages/Wiaoj.Security.DependencyInjection) | 0.5.1-alpha | wiaoj | Dependency injection and configuration for Wiaoj.Security services. |
| 2026-12-06 01:13:30 | [Wiaoj.Idempotency.Redis](https://www.nuget.org/packages/Wiaoj.Idempotency.Redis) | 0.5.1-alpha | wiaoj | Redis-backed idempotency storage. |
| 2026-12-06 01:13:33 | [Wiaoj.RateLimiting.Abstractions](https://www.nuget.org/packages/Wiaoj.RateLimiting.Abstractions) | 0.5.1-alpha | wiaoj | Contracts for application rate limiting strategies. |
| 2026-12-06 01:13:35 | [Wiaoj.Security.EntityFrameworkCore](https://www.nuget.org/packages/Wiaoj.Security.EntityFrameworkCore) | 0.5.1-alpha | wiaoj | Entity Framework Core encryption key storage for Wiaoj.Security. |
| 2026-12-06 01:13:38 | [Wiaoj.Security.Testing](https://www.nuget.org/packages/Wiaoj.Security.Testing) | 0.5.1-alpha | wiaoj | Test doubles and in-memory infrastructure for Wiaoj.Security integration tests. |
| 2026-12-06 01:13:41 | [Wiaoj.Serialization.Compression](https://www.nuget.org/packages/Wiaoj.Serialization.Compression) | 0.5.1-alpha | wiaoj | Compression decorators (Gzip, Brotli) for Wiaoj Serializers. |
| 2026-12-06 01:13:48 | [Wiaoj.Concurrency](https://www.nuget.org/packages/Wiaoj.Concurrency) | 0.5.1-alpha | wiaoj | Asynchronous synchronization primitives, keyed locking, and atomic helpers for… |
| 2026-12-06 01:13:51 | [Wiaoj.Pagination.Signing](https://www.nuget.org/packages/Wiaoj.Pagination.Signing) | 0.5.1-alpha | wiaoj | Optional policy-scoped cursor signing for Wiaoj Pagination. |
| 2026-12-06 01:13:55 | [Wiaoj.Serialization.Bson](https://www.nuget.org/packages/Wiaoj.Serialization.Bson) | 0.5.1-alpha | wiaoj | MongoDB.Bson implementation for Wiaoj Serialization. |
| 2026-12-06 01:14:00 | [Wiaoj.Querying](https://www.nuget.org/packages/Wiaoj.Querying) | 0.5.1-alpha | wiaoj | Query composition for filtering and sorting application data. |
| 2026-12-06 01:14:03 | [Wiaoj.RateLimiting.AspNetCore](https://www.nuget.org/packages/Wiaoj.RateLimiting.AspNetCore) | 0.5.1-alpha | wiaoj | ASP.NET Core integration for Wiaoj rate limiting. |
| 2026-12-06 01:14:06 | [Wiaoj.Serialization.YamlDotNet](https://www.nuget.org/packages/Wiaoj.Serialization.YamlDotNet) | 0.5.1-alpha | wiaoj | YAML serialization implementation for Wiaoj Serialization using YamlDotNet. |
| 2026-12-06 01:14:12 | [Wiaoj.Pagination](https://www.nuget.org/packages/Wiaoj.Pagination) | 0.5.1-alpha | wiaoj | Pagination contracts and helpers for application data. |
| 2026-12-06 01:14:14 | [Wiaoj.Preconditions](https://www.nuget.org/packages/Wiaoj.Preconditions) | 0.5.1-alpha | wiaoj | Zero-dependency, high-performance guard clauses for defensive programming in .N… |
| 2026-12-06 01:14:19 | [Wiaoj.Identifiers.Abstractions](https://www.nuget.org/packages/Wiaoj.Identifiers.Abstractions) | 0.5.1-alpha | wiaoj | Shared contracts for typed identifier and codec implementations. |
| 2026-12-06 01:14:24 | [Wiaoj.Pagination.AspNetCore](https://www.nuget.org/packages/Wiaoj.Pagination.AspNetCore) | 0.5.1-alpha | wiaoj | ASP.NET Core integration for Wiaoj pagination. |
| 2026-12-06 01:14:26 | [Wiaoj.Security.Abstractions](https://www.nuget.org/packages/Wiaoj.Security.Abstractions) | 0.5.1-alpha | wiaoj | Contracts for secret protection, master keys, and encryption key storage. |
| 2026-12-06 01:14:28 | [Wiaoj.Querying.Pagination.EntityFrameworkCore](https://www.nuget.org/packages/Wiaoj.Querying.Pagination.EntityFrameworkCore) | 0.5.1-alpha | wiaoj | Applies Wiaoj queries and pagination to Entity Framework Core data. |
| 2026-12-06 01:14:32 | [Wiaoj.BloomFilter](https://www.nuget.org/packages/Wiaoj.BloomFilter) | 0.5.1-alpha | wiaoj | Bloom filter implementations for approximate membership tests. |
| 2026-12-06 01:14:35 | [Wiaoj.Identifiers.Security](https://www.nuget.org/packages/Wiaoj.Identifiers.Security) | 0.5.1-alpha | wiaoj | Security-focused codecs for Wiaoj identifiers. |
| 2026-12-06 01:14:38 | [Wiaoj.BloomFilter.Abstractions](https://www.nuget.org/packages/Wiaoj.BloomFilter.Abstractions) | 0.5.1-alpha | wiaoj | Contracts for Bloom filters and their registration. |
| 2026-12-06 01:14:40 | [Wiaoj.Ddd](https://www.nuget.org/packages/Wiaoj.Ddd) | 0.5.1-alpha | wiaoj | Core implementation for Wiaoj DDD, including in-memory Domain Event Dispatcher… |
| 2026-12-06 01:14:42 | [Wiaoj.Serialization.SystemTextJson](https://www.nuget.org/packages/Wiaoj.Serialization.SystemTextJson) | 0.5.1-alpha | wiaoj | High-performance System.Text.Json implementation for Wiaoj Serialization with c… |
| 2026-12-06 01:14:45 | [Wiaoj.Extensions](https://www.nuget.org/packages/Wiaoj.Extensions) | 0.5.1-alpha | wiaoj | High-performance, general-purpose extension methods for the Wiaoj ecosystem. Bu… |
| 2026-12-06 01:14:48 | [Wiaoj.Security](https://www.nuget.org/packages/Wiaoj.Security) | 0.5.1-alpha | wiaoj | Context-scoped secret protection and encryption key management. |
| 2026-12-06 01:14:50 | [Wiaoj.Serialization.Transcoding](https://www.nuget.org/packages/Wiaoj.Serialization.Transcoding) | 0.5.1-alpha | wiaoj | Transcoding capabilities for Wiaoj Serialization, allowing conversion between d… |
| 2026-12-06 01:14:54 | [Wiaoj.Net](https://www.nuget.org/packages/Wiaoj.Net) | 0.5.1-alpha | wiaoj | Network helpers, DNS resolution, and outbound connection policies for .NET. |
| 2026-12-06 01:14:56 | [Wiaoj.Querying.AspNetCore](https://www.nuget.org/packages/Wiaoj.Querying.AspNetCore) | 0.5.1-alpha | wiaoj | ASP.NET Core integration for Wiaoj query contracts. |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
