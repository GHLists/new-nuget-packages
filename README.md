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

## Latest list — 2026-12-29 05:21 UTC

New packages created between 2026-12-29 04:21 UTC and 2026-12-29 05:21 UTC.

[Full CSV](data/new-nuget-packages-2026-12-29T05-21-46-926467Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-29 04:23:24 | [Muonroi.SecurityTesting.Testcontainers](https://www.nuget.org/packages/Muonroi.SecurityTesting.Testcontainers) | 1.0.1 | Le Anh Phi | Optional Testcontainers PostgreSQL, SQL Server, and MySQL database container pr… |
| 2026-12-29 04:23:27 | [Muonroi.Mediator.SourceGenerators](https://www.nuget.org/packages/Muonroi.Mediator.SourceGenerators) | 1.0.1 | Le Anh Phi | Roslyn incremental source generator for Muonroi.Mediator.Core — compile-time Na… |
| 2026-12-29 04:23:32 | [Muonroi.SecurityTesting.Abstractions](https://www.nuget.org/packages/Muonroi.SecurityTesting.Abstractions) | 1.0.1 | Le Anh Phi | Zero-dependency contracts, security graph models, attributes, and extensibility… |
| 2026-12-29 04:23:39 | [Muonroi.Logging.Core](https://www.nuget.org/packages/Muonroi.Logging.Core) | 1.0.1 | Le Anh Phi | Standalone, zero-dependency, NativeAOT-compatible structured logging engine wit… |
| 2026-12-29 04:23:40 | [Muonroi.Mediator.Core](https://www.nuget.org/packages/Muonroi.Mediator.Core) | 1.0.1 | Le Anh Phi | Standalone, zero-dependency, NativeAOT-compatible CQRS mediator core with compi… |
| 2026-12-29 04:23:43 | [Muonroi.Mapper.SourceGenerators](https://www.nuget.org/packages/Muonroi.Mapper.SourceGenerators) | 1.0.1 | Le Anh Phi | Roslyn incremental source generator for Muonroi.Mapper — compile-time, zero-ref… |
| 2026-12-29 04:23:44 | [Muonroi.SecurityTesting.Extensions.Muonroi](https://www.nuget.org/packages/Muonroi.SecurityTesting.Extensions.Muonroi) | 1.0.1 | Le Anh Phi | Optional Muonroi ecosystem host customizer and sandbox spies (IMLog, IMessageRo… |
| 2026-12-29 04:35:26 | [Soenneker.AlphaVantage.HttpClients](https://www.nuget.org/packages/Soenneker.AlphaVantage.HttpClients) | 11.0.1 | Jake Soenneker | A thread-safe singleton HttpClient for AlphaVantage's OpenAPI integration. |
| 2026-12-29 04:39:43 | [Soenneker.AlphaVantage.OpenApiClient](https://www.nuget.org/packages/Soenneker.AlphaVantage.OpenApiClient) | 11.0.1 | Jake Soenneker | A generated Kiota client for Alpha Vantage MCP tools. |
| 2026-12-29 04:40:23 | [Kruved.WhatsApp.Client](https://www.nuget.org/packages/Kruved.WhatsApp.Client) | 1.0.0 | Kruved | WhatsApp Business Cloud API client library supporting messaging, media, templat… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
