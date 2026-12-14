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

## Latest list — 2026-12-14 04:21 UTC

New packages created between 2026-12-14 03:20 UTC and 2026-12-14 04:21 UTC.

[Full CSV](data/new-nuget-packages-2026-12-14T04-21-06-400912Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-14 04:04:08 | [Sinew](https://www.nuget.org/packages/Sinew) | 1.0.0 | Sinew contributors | Sinew dispatcher, a MediatR alternative for .NET, with a source generator and a… |
| 2026-12-14 04:04:09 | [Sinew.Abstractions](https://www.nuget.org/packages/Sinew.Abstractions) | 1.0.0 | Sinew contributors | Message, handler, dispatcher and caller contracts for Sinew. Reference this pac… |
| 2026-12-14 04:04:10 | [Sinew.AspNetCore](https://www.nuget.org/packages/Sinew.AspNetCore) | 1.0.0 | Sinew contributors | ASP.NET Core entry adapter for Sinew: binds commands and queries to minimal API… |
| 2026-12-14 04:04:11 | [Sinew.Compat.MediatR](https://www.nuget.org/packages/Sinew.Compat.MediatR) | 1.0.0 | Sinew contributors | MediatR-shaped interfaces (IRequest, IRequestHandler, INotification, ISender, I… |
| 2026-12-14 04:04:12 | [Sinew.Interop](https://www.nuget.org/packages/Sinew.Interop) | 1.0.0 | Sinew contributors | Wire profiles for exchanging messages with systems that do not speak CloudEvent… |
| 2026-12-14 04:04:14 | [Sinew.Messaging](https://www.nuget.org/packages/Sinew.Messaging) | 1.0.0 | Sinew contributors | Durable messaging for Sinew: message envelope and serializer, transport SPI, tr… |
| 2026-12-14 04:04:15 | [Sinew.Messaging.KeyVault](https://www.nuget.org/packages/Sinew.Messaging.KeyVault) | 1.0.0 | Sinew contributors | Azure Key Vault key provider for Sinew message encryption. Data keys are wrappe… |
| 2026-12-14 04:04:16 | [Sinew.Store.EntityFrameworkCore](https://www.nuget.org/packages/Sinew.Store.EntityFrameworkCore) | 1.0.0 | Sinew contributors | EF Core message store for Sinew: staged messages are saved by the application's… |
| 2026-12-14 04:04:17 | [Sinew.Store.PostgreSql](https://www.nuget.org/packages/Sinew.Store.PostgreSql) | 1.0.0 | Sinew contributors | PostgreSQL message store for Sinew: transactional outbox, inbox, saga state and… |
| 2026-12-14 04:04:19 | [Sinew.Testing](https://www.nuget.org/packages/Sinew.Testing) | 1.0.0 | Sinew contributors | Test host, fake dispatcher and test callers for Sinew. Runs the real pipeline i… |
| 2026-12-14 04:04:20 | [Sinew.Testing.Conformance](https://www.nuget.org/packages/Sinew.Testing.Conformance) | 1.0.0 | Sinew contributors | Conformance test kit for Sinew transport and store adapters. Derive a test clas… |
| 2026-12-14 04:04:21 | [Sinew.Tool](https://www.nuget.org/packages/Sinew.Tool) | 1.0.0 | Sinew contributors | The sinew command line tool: writes the route manifest of a Sinew application,… |
| 2026-12-14 04:04:22 | [Sinew.Transport.AzureFunctions](https://www.nuget.org/packages/Sinew.Transport.AzureFunctions) | 1.0.0 | Sinew contributors | Azure Functions isolated-worker adapter for Sinew: runs the Sinew consumer pipe… |
| 2026-12-14 04:04:24 | [Sinew.Transport.AzureServiceBus](https://www.nuget.org/packages/Sinew.Transport.AzureServiceBus) | 1.0.0 | Sinew contributors | Azure Service Bus transport for Sinew: queues and topics with subscriptions, na… |
| 2026-12-14 04:04:25 | [Sinew.Transport.AzureStorageQueues](https://www.nuget.org/packages/Sinew.Transport.AzureStorageQueues) | 1.0.0 | Sinew contributors | Azure Storage Queues transport for Sinew. A low-cost queue with a 64 KB message… |
| 2026-12-14 04:04:26 | [Sinew.Transport.InMemory](https://www.nuget.org/packages/Sinew.Transport.InMemory) | 1.0.0 | Sinew contributors | In-process transport for Sinew tests and development. Messages live in memory a… |
| 2026-12-14 04:04:27 | [Sinew.Transport.RabbitMq](https://www.nuget.org/packages/Sinew.Transport.RabbitMq) | 1.0.0 | Sinew contributors | RabbitMQ transport for Sinew over AMQP 0-9-1: durable quorum queues, publisher… |
| 2026-12-14 04:04:29 | [Sinew.Validation](https://www.nuget.org/packages/Sinew.Validation) | 1.0.0 | Sinew contributors | Validates Sinew messages with DataAnnotations through Microsoft.Extensions.Vali… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
