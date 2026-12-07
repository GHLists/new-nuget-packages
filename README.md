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

## Latest list — 2026-12-07 07:22 UTC

New packages created between 2026-12-07 06:18 UTC and 2026-12-07 07:22 UTC.

[Full CSV](data/new-nuget-packages-2026-12-07T07-22-11-255588Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-07 06:22:36 | [Enigma-Framework](https://www.nuget.org/packages/Enigma-Framework) | 1.0.0 | Enigma | A fast, fully async, Express-style web microframework for .NET on Linux (epoll). |
| 2026-12-07 06:45:36 | [Codeer.LowCode.Blazor.Connectors.DeskNets](https://www.nuget.org/packages/Codeer.LowCode.Blazor.Connectors.DeskNets) | 0.1.0 | Codeer | Client-side fields for Codeer.LowCode.Blazor.Connectors.DeskNets. Includes the… |
| 2026-12-07 06:45:46 | [Codeer.LowCode.Blazor.Connectors.DeskNets.Designer](https://www.nuget.org/packages/Codeer.LowCode.Blazor.Connectors.DeskNets.Designer) | 0.1.0 | Codeer | Designer support for Codeer.LowCode.Blazor.Connectors.DeskNets.Server. Register… |
| 2026-12-07 06:45:57 | [Codeer.LowCode.Blazor.Connectors.DeskNets.Server](https://www.nuget.org/packages/Codeer.LowCode.Blazor.Connectors.DeskNets.Server) | 0.1.0 | Codeer | desknet's NEO (AppSuite) connector for Codeer.LowCode.Blazor. Binds modules to… |
| 2026-12-07 07:10:53 | [Azure.AI.AgentServer.Core](https://www.nuget.org/packages/Azure.AI.AgentServer.Core) | 1.0.0 | Microsoft | Shared foundation for Azure AI Agent Server packages — provides port binding, h… |
| 2026-12-07 07:13:15 | [WeValidation](https://www.nuget.org/packages/WeValidation) | 0.1.2 | Emre CIRIK | Free, open-source, strongly-typed fluent validation for .NET: expression-based… |
| 2026-12-07 07:13:21 | [WeMediator](https://www.nuget.org/packages/WeMediator) | 0.1.2 | Emre CIRIK | Free, open-source mediator for .NET — MIT. Requests, notifications, streams and… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
