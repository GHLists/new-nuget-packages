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

## Latest list — 2026-12-31 17:18 UTC

New packages created between 2026-12-31 16:22 UTC and 2026-12-31 17:18 UTC.

[Full CSV](data/new-nuget-packages-2026-12-31T17-18-52-242238Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-31 16:25:21 | [Scheat](https://www.nuget.org/packages/Scheat) | 1.0.0 | Taiizor | Lossless compression that looks inside your files: ZIP, Office, PDF, PNG, JPEG,… |
| 2026-12-31 16:30:19 | [AdaskoTheBeAsT.Interop.Unmanaged.Generators](https://www.nuget.org/packages/AdaskoTheBeAsT.Interop.Unmanaged.Generators) | 6.0.0 | Adam "AdaskoTheBeAsT" Plucińs… | Incremental Roslyn source generator and raw-ABI diagnostics for AdaskoTheBeAsT.… |
| 2026-12-31 16:34:00 | [Pimitly.Encryption](https://www.nuget.org/packages/Pimitly.Encryption) | 0.0.1 | pimitly | Name reservation for Pimitly.Encryption on nuget.org. The real .NET SDK publish… |
| 2026-12-31 16:35:12 | [Elsa.Alterations.Rebus](https://www.nuget.org/packages/Elsa.Alterations.Rebus) | 3.12.0 | Elsa Workflows Community | Provides alteration background job runners using Rebus. |
| 2026-12-31 16:35:16 | [Elsa.Caching.Distributed.Rebus](https://www.nuget.org/packages/Elsa.Caching.Distributed.Rebus) | 3.12.0 | Elsa Workflows Community | Provides distributed caching services leveraging Rebus for transport of signals. |
| 2026-12-31 16:35:48 | [Elsa.ServiceBus.Rebus.AzureServiceBus](https://www.nuget.org/packages/Elsa.ServiceBus.Rebus.AzureServiceBus) | 3.12.0 | Elsa Workflows Community | Provides Azure Service Bus transport configuration for Elsa's Rebus integration. |
| 2026-12-31 16:35:48 | [Elsa.ServiceBus.Rebus.RabbitMq](https://www.nuget.org/packages/Elsa.ServiceBus.Rebus.RabbitMq) | 3.12.0 | Elsa Workflows Community | Provides RabbitMQ transport configuration for Elsa's Rebus integration. |
| 2026-12-31 16:38:10 | [Raan03.MarkDown.Core](https://www.nuget.org/packages/Raan03.MarkDown.Core) | 1.0.0 | Raan03 | I created this project because I did not find an easy to use mark down splitter… |
| 2026-12-31 16:39:56 | [Qodalis.Server.Plugin.Site.EfCore](https://www.nuget.org/packages/Qodalis.Server.Plugin.Site.EfCore) | 3.4.0 | Nicolae Lupei | Entity Framework Core store for the Qodalis Server site plugin: its own DbConte… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
