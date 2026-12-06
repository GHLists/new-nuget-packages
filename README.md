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

## Latest list — 2026-12-06 10:21 UTC

New packages created between 2026-12-06 09:20 UTC and 2026-12-06 10:21 UTC.

[Full CSV](data/new-nuget-packages-2026-12-06T10-21-38-635954Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-06 09:28:11 | [Auxilia.Workflows](https://www.nuget.org/packages/Auxilia.Workflows) | 0.8.0 | Felix Klakow | The Auxilia workflow SDK — author signed, stateful workflow programs that run i… |
| 2026-12-06 09:28:11 | [Auxilia.Workflows.TestRunner](https://www.nuget.org/packages/Auxilia.Workflows.TestRunner) | 0.8.0 | Felix Klakow | The test-runner contracts of the Auxilia workflow SDK: RequiresTestRunner, the… |
| 2026-12-06 09:28:12 | [Auxilia.Workflows.PullRequestAccess](https://www.nuget.org/packages/Auxilia.Workflows.PullRequestAccess) | 0.8.0 | Felix Klakow | The pull-request contracts of the Auxilia workflow SDK: RequiresPullRequestAcce… |
| 2026-12-06 09:28:13 | [Auxilia.Workflows.AiAgent](https://www.nuget.org/packages/Auxilia.Workflows.AiAgent) | 0.8.0 | Felix Klakow | The AI-agent contracts of the Auxilia workflow SDK: RequiresAiAgent, the coding… |
| 2026-12-06 09:28:14 | [Auxilia.Messaging](https://www.nuget.org/packages/Auxilia.Messaging) | 0.8.0 | Felix Klakow | The Auxilia message-bus abstraction (IMessageBusClient) with its RabbitMQ imple… |
| 2026-12-06 09:28:14 | [Auxilia.Workflows.TaskSource](https://www.nuget.org/packages/Auxilia.Workflows.TaskSource) | 0.8.0 | Felix Klakow | The work-item contracts of the Auxilia workflow SDK: RequiresTaskSource / Requi… |
| 2026-12-06 09:28:15 | [Auxilia.Workflows.SourceControl](https://www.nuget.org/packages/Auxilia.Workflows.SourceControl) | 0.8.0 | Felix Klakow | The source-control contracts of the Auxilia workflow SDK: RequiresSourceControl… |
| 2026-12-06 09:30:50 | [Tyto.Outbox](https://www.nuget.org/packages/Tyto.Outbox) | 0.2.0-alpha | Wiaoj | Core capturing middleware, deterministic message ID derivation, and relay hoste… |
| 2026-12-06 09:30:50 | [Tyto.Caching.Redis](https://www.nuget.org/packages/Tyto.Caching.Redis) | 0.2.0-alpha | Wiaoj | Package Description |
| 2026-12-06 09:30:51 | [Tyto.Locking](https://www.nuget.org/packages/Tyto.Locking) | 0.2.0-alpha | Wiaoj | Package Description |
| 2026-12-06 09:30:51 | [Tyto.Transports.InMemory](https://www.nuget.org/packages/Tyto.Transports.InMemory) | 0.2.0-alpha | Wiaoj | Package Description |
| 2026-12-06 09:30:52 | [Tyto.Batching](https://www.nuget.org/packages/Tyto.Batching) | 0.2.0-alpha | Wiaoj | Package Description |
| 2026-12-06 09:30:52 | [Tyto.Gateway.Sse.Backplane](https://www.nuget.org/packages/Tyto.Gateway.Sse.Backplane) | 0.2.0-alpha | Wiaoj | Optional multi-node distribution for Tyto.Gateway.Sse over the Tyto backplane:… |
| 2026-12-06 09:30:53 | [Tyto.Gateway](https://www.nuget.org/packages/Tyto.Gateway) | 0.2.0-alpha | Wiaoj | Package Description |
| 2026-12-06 09:30:53 | [Tyto.Rpc.Abstractions](https://www.nuget.org/packages/Tyto.Rpc.Abstractions) | 0.2.0-alpha | Wiaoj | Package Description |
| 2026-12-06 09:30:54 | [Tyto.Transports.Kafka](https://www.nuget.org/packages/Tyto.Transports.Kafka) | 0.2.0-alpha | Wiaoj | Package Description |
| 2026-12-06 09:30:54 | [Tyto.DeadLettering.Abstractions](https://www.nuget.org/packages/Tyto.DeadLettering.Abstractions) | 0.2.0-alpha | Wiaoj | Package Description |
| 2026-12-06 09:30:54 | [Tyto.Rpc.Http](https://www.nuget.org/packages/Tyto.Rpc.Http) | 0.2.0-alpha | Wiaoj | Package Description |
| 2026-12-06 09:30:55 | [Tyto.DependencyInjection](https://www.nuget.org/packages/Tyto.DependencyInjection) | 0.2.0-alpha | Wiaoj | Package Description |
| 2026-12-06 09:30:55 | [Tyto.Inbox](https://www.nuget.org/packages/Tyto.Inbox) | 0.2.0-alpha | Wiaoj | Core coordinator and transaction participant for the Tyto Inbox pattern. |
| 2026-12-06 09:30:56 | [Tyto.Testing](https://www.nuget.org/packages/Tyto.Testing) | 0.2.0-alpha | Wiaoj | Package Description |
| 2026-12-06 09:30:56 | [Tyto.Versioning](https://www.nuget.org/packages/Tyto.Versioning) | 0.2.0-alpha | Wiaoj | Package Description |
| 2026-12-06 09:30:57 | [Tyto.Inbox.EntityFrameworkCore](https://www.nuget.org/packages/Tyto.Inbox.EntityFrameworkCore) | 0.2.0-alpha | Wiaoj | A transactional inbox for Tyto consumers: a message has its effect once, record… |
| 2026-12-06 09:30:57 | [Tyto.Transactions.EntityFrameworkCore](https://www.nuget.org/packages/Tyto.Transactions.EntityFrameworkCore) | 0.2.0-alpha | Wiaoj | Package Description |
| 2026-12-06 09:30:58 | [Tyto.Locking.Redis](https://www.nuget.org/packages/Tyto.Locking.Redis) | 0.2.0-alpha | Wiaoj | Package Description |
| 2026-12-06 09:30:58 | [Tyto.Gateway.Sse](https://www.nuget.org/packages/Tyto.Gateway.Sse) | 0.2.0-alpha | Wiaoj | Package Description |
| 2026-12-06 09:30:59 | [Tyto.Rpc.Server](https://www.nuget.org/packages/Tyto.Rpc.Server) | 0.2.0-alpha | Wiaoj | Package Description |
| 2026-12-06 09:30:59 | [Tyto.Saga.EntityFrameworkCore](https://www.nuget.org/packages/Tyto.Saga.EntityFrameworkCore) | 0.2.0-alpha | Wiaoj | Package Description |
| 2026-12-06 09:30:59 | [Tyto.Caching](https://www.nuget.org/packages/Tyto.Caching) | 0.2.0-alpha | Wiaoj | Modern, high-performance distributed hybrid caching (L1+L2) library for .NET wi… |
| 2026-12-06 09:31:00 | [Tyto.Saga.Abstractions](https://www.nuget.org/packages/Tyto.Saga.Abstractions) | 0.2.0-alpha | Wiaoj | Package Description |
| 2026-12-06 09:31:00 | [Tyto.Transports.RabbitMq](https://www.nuget.org/packages/Tyto.Transports.RabbitMq) | 0.2.0-alpha | Wiaoj | Package Description |
| 2026-12-06 09:31:01 | [Tyto](https://www.nuget.org/packages/Tyto) | 0.2.0-alpha | Wiaoj | Package Description |
| 2026-12-06 09:31:01 | [Tyto.Transports.Postgres](https://www.nuget.org/packages/Tyto.Transports.Postgres) | 0.2.0-alpha | Wiaoj | Package Description |
| 2026-12-06 09:31:02 | [Tyto.Rpc.Caching](https://www.nuget.org/packages/Tyto.Rpc.Caching) | 0.2.0-alpha | Wiaoj | Transparent, high-performance client-side caching decorator for Tyto RPC. |
| 2026-12-06 09:31:02 | [Tyto.Backplane.InMemory](https://www.nuget.org/packages/Tyto.Backplane.InMemory) | 0.2.0-alpha | Wiaoj | Package Description |
| 2026-12-06 09:31:03 | [Tyto.Materializer.InMemory](https://www.nuget.org/packages/Tyto.Materializer.InMemory) | 0.2.0-alpha | Wiaoj | Package Description |
| 2026-12-06 09:31:03 | [Tyto.Materializer.Redis](https://www.nuget.org/packages/Tyto.Materializer.Redis) | 0.2.0-alpha | Wiaoj | Redis storage provider for Tyto.Materializer using Lua scripts and binary seria… |
| 2026-12-06 09:31:04 | [Tyto.Rpc.Hosting.AspNetCore](https://www.nuget.org/packages/Tyto.Rpc.Hosting.AspNetCore) | 0.2.0-alpha | Wiaoj | Package Description |
| 2026-12-06 09:31:04 | [Tyto.DeadLettering.EntityFrameworkCore](https://www.nuget.org/packages/Tyto.DeadLettering.EntityFrameworkCore) | 0.2.0-alpha | Wiaoj | Package Description |
| 2026-12-06 09:31:05 | [Tyto.Materializer](https://www.nuget.org/packages/Tyto.Materializer) | 0.2.0-alpha | Wiaoj | Package Description |
| 2026-12-06 09:31:05 | [Tyto.Caching.Memory](https://www.nuget.org/packages/Tyto.Caching.Memory) | 0.2.0-alpha | Wiaoj | Package Description |
| 2026-12-06 09:31:05 | [Tyto.Versioning.Abstractions](https://www.nuget.org/packages/Tyto.Versioning.Abstractions) | 0.2.0-alpha | Wiaoj | Package Description |
| 2026-12-06 09:31:06 | [Tyto.DeadLettering](https://www.nuget.org/packages/Tyto.DeadLettering) | 0.2.0-alpha | Wiaoj | Package Description |
| 2026-12-06 09:31:06 | [Tyto.Backplane.Redis](https://www.nuget.org/packages/Tyto.Backplane.Redis) | 0.2.0-alpha | Wiaoj | Package Description |
| 2026-12-06 09:31:07 | [Tyto.Saga](https://www.nuget.org/packages/Tyto.Saga) | 0.2.0-alpha | Wiaoj | Package Description |
| 2026-12-06 09:31:07 | [Tyto.Caching.Backplane](https://www.nuget.org/packages/Tyto.Caching.Backplane) | 0.2.0-alpha | Wiaoj | Multi-node distributed L1 cache invalidation and synchronization support for Ty… |
| 2026-12-06 09:31:08 | [Tyto.Transports.Abstractions](https://www.nuget.org/packages/Tyto.Transports.Abstractions) | 0.2.0-alpha | Wiaoj | Package Description |
| 2026-12-06 09:31:08 | [Tyto.Outbox.EntityFrameworkCore](https://www.nuget.org/packages/Tyto.Outbox.EntityFrameworkCore) | 0.2.0-alpha | Wiaoj | Entity Framework Core persistence, transaction participant, and db.Outbox() ext… |
| 2026-12-06 09:31:09 | [Tyto.Saga.Testing](https://www.nuget.org/packages/Tyto.Saga.Testing) | 0.2.0-alpha | Wiaoj | Package Description |
| 2026-12-06 09:31:09 | [Tyto.Caching.Abstractions](https://www.nuget.org/packages/Tyto.Caching.Abstractions) | 0.2.0-alpha | Wiaoj | Package Description |
| 2026-12-06 09:31:10 | [Tyto.Rpc](https://www.nuget.org/packages/Tyto.Rpc) | 0.2.0-alpha | Wiaoj | Package Description |
| 2026-12-06 09:31:10 | [Tyto.Backplane.Abstractions](https://www.nuget.org/packages/Tyto.Backplane.Abstractions) | 0.2.0-alpha | Wiaoj | Package Description |
| 2026-12-06 09:31:10 | [Tyto.Outbox.Abstractions](https://www.nuget.org/packages/Tyto.Outbox.Abstractions) | 0.2.0-alpha | Wiaoj | Abstractions and contracts for the Tyto Transactional Outbox pattern. |
| 2026-12-06 09:31:11 | [Tyto.Locking.Abstractions](https://www.nuget.org/packages/Tyto.Locking.Abstractions) | 0.2.0-alpha | Wiaoj | Package Description |
| 2026-12-06 09:31:11 | [Tyto.Backplane.Postgres](https://www.nuget.org/packages/Tyto.Backplane.Postgres) | 0.2.0-alpha | Wiaoj | PostgreSQL LISTEN/NOTIFY provider for the Tyto backplane: best-effort broadcast… |
| 2026-12-06 09:31:12 | [Tyto.Materializer.EntityFrameworkCore](https://www.nuget.org/packages/Tyto.Materializer.EntityFrameworkCore) | 0.2.0-alpha | Wiaoj | Package Description |
| 2026-12-06 09:31:12 | [Tyto.Inbox.Abstractions](https://www.nuget.org/packages/Tyto.Inbox.Abstractions) | 0.2.0-alpha | Wiaoj | Abstractions and contracts for the Tyto Inbox pattern. |
| 2026-12-06 09:31:13 | [Tyto.Abstractions](https://www.nuget.org/packages/Tyto.Abstractions) | 0.2.0-alpha | Wiaoj | Package Description |
| 2026-12-06 09:31:13 | [Tyto.Caching.Locking](https://www.nuget.org/packages/Tyto.Caching.Locking) | 0.2.0-alpha | Wiaoj | Package Description |
| 2026-12-06 09:31:13 | [Tyto.Backplane](https://www.nuget.org/packages/Tyto.Backplane) | 0.2.0-alpha | Wiaoj | Package Description |
| 2026-12-06 09:31:14 | [Tyto.Gateway.Abstractions](https://www.nuget.org/packages/Tyto.Gateway.Abstractions) | 0.2.0-alpha | Wiaoj | Package Description |
| 2026-12-06 09:31:14 | [Tyto.Rpc.Client](https://www.nuget.org/packages/Tyto.Rpc.Client) | 0.2.0-alpha | Wiaoj | Package Description |
| 2026-12-06 09:31:15 | [Tyto.Rpc.InProcess](https://www.nuget.org/packages/Tyto.Rpc.InProcess) | 0.2.0-alpha | Wiaoj | Package Description |
| 2026-12-06 09:39:17 | [VeloxDev.Cli.Protocol](https://www.nuget.org/packages/VeloxDev.Cli.Protocol) | 14.1.0 | Axvser | Host-service contract for assemblies loaded into the VeloxDev CLI. A node libra… |
| 2026-12-06 09:43:44 | [C-Sharp-V.ContractCatalog-Debug](https://www.nuget.org/packages/C-Sharp-V.ContractCatalog-Debug) | 4.0.1 | David Le Bansais | A catalog of all contracts available to C#V components. |
| 2026-12-06 09:43:46 | [C-Sharp-V.ContractCatalog](https://www.nuget.org/packages/C-Sharp-V.ContractCatalog) | 4.0.1 | David Le Bansais | A catalog of all contracts available to C#V components. |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
