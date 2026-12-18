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

## Latest list — 2026-12-18 20:19 UTC

New packages created between 2026-12-18 19:21 UTC and 2026-12-18 20:19 UTC.

[Full CSV](data/new-nuget-packages-2026-12-18T20-19-53-894182Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-18 19:31:30 | [RautingTech.FlowTrace](https://www.nuget.org/packages/RautingTech.FlowTrace) | 1.2026.12.2 | RautingTech Inc. | Paste a Dataverse record id or URL and Flow Trace shows everything that touched… |
| 2026-12-18 19:32:53 | [OutboxKit.EntityFrameworkCore](https://www.nuget.org/packages/OutboxKit.EntityFrameworkCore) | 0.1.0 | Vasco Silva | EF Core support for OutboxKit: outbox messages mapped in your DbContext and sav… |
| 2026-12-18 19:32:54 | [OutboxKit](https://www.nuget.org/packages/OutboxKit) | 0.1.0 | Vasco Silva | Transactional outbox and inbox for .NET: messages saved in the same transaction… |
| 2026-12-18 19:32:55 | [OutboxKit.Kafka](https://www.nuget.org/packages/OutboxKit.Kafka) | 0.1.0 | Vasco Silva | Kafka transport for OutboxKit: an idempotent producer with acks from all in-syn… |
| 2026-12-18 19:32:55 | [OutboxKit.RabbitMQ](https://www.nuget.org/packages/OutboxKit.RabbitMQ) | 0.1.0 | Vasco Silva | RabbitMQ transport for OutboxKit: every outbox message is published as persiste… |
| 2026-12-18 19:32:56 | [OutboxKit.AzureServiceBus](https://www.nuget.org/packages/OutboxKit.AzureServiceBus) | 0.1.0 | Vasco Silva | Azure Service Bus transport for OutboxKit: every outbox message goes to a queue… |
| 2026-12-18 19:32:56 | [OutboxKit.AspNetCore](https://www.nuget.org/packages/OutboxKit.AspNetCore) | 0.1.0 | Vasco Silva | ASP.NET Core endpoints for OutboxKit: list dead-lettered messages, send them ag… |
| 2026-12-18 19:37:31 | [CData.Greenhouse.EntityFrameworkCore10](https://www.nuget.org/packages/CData.Greenhouse.EntityFrameworkCore10) | 26.0.9848 | CData Software, Inc. | Enables you to use standard drivers to connect to Greenhouse objects. Just spec… |
| 2026-12-18 19:40:02 | [Epahichan.Sign](https://www.nuget.org/packages/Epahichan.Sign) | 0.1.0 | ePahichan | Sign a PDF from a .NET app with the certificate on the person's phone. |
| 2026-12-18 19:40:07 | [Epahichan.Sign.Windows](https://www.nuget.org/packages/Epahichan.Sign.Windows) | 0.1.0 | ePahichan | Sign a PDF from a Windows app (WinUI, WPF, Windows Forms) with the certificate… |
| 2026-12-18 19:41:18 | [SqlMigrationGuard](https://www.nuget.org/packages/SqlMigrationGuard) | 1.1.0 | Pratik C. Ghag | Static analyzer, CI gate (SARIF/Markdown), and MCP server that detects producti… |
| 2026-12-18 19:57:39 | [Epahichan.Sign.Maui](https://www.nuget.org/packages/Epahichan.Sign.Maui) | 0.1.0 | ePahichan | Sign a PDF from a .NET MAUI app with the certificate on the person's phone. |
| 2026-12-18 20:08:31 | [nmdbx.Orm](https://www.nuget.org/packages/nmdbx.Orm) | 0.15.0.5 | Anatoly Zhmur | Basic object mapping for nmdbx: stores entities marked with [NmdbxEntity] in li… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
