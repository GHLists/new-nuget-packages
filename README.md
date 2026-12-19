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

## Latest list — 2026-12-19 16:19 UTC

New packages created between 2026-12-19 15:21 UTC and 2026-12-19 16:19 UTC.

[Full CSV](data/new-nuget-packages-2026-12-19T16-19-33-06751Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-19 15:22:56 | [JSdotNet.Results](https://www.nuget.org/packages/JSdotNet.Results) | 1.0.23 | Job Schepers | Result and Result<T> as C# unions of Ok and Failure: the outcome of an operatio… |
| 2026-12-19 15:22:57 | [JSdotNet.Domain](https://www.nuget.org/packages/JSdotNet.Domain) | 1.0.23 | Job Schepers | Entity and aggregate bases, and named domain rules whose violations come back a… |
| 2026-12-19 15:22:58 | [JSdotNet.Domain.Testing](https://www.nuget.org/packages/JSdotNet.Domain.Testing) | 1.0.23 | Job Schepers | Proves JSdotNet.Domain rules in xUnit v3: a [ProofFact] test runs with its rule… |
| 2026-12-19 15:22:59 | [JSdotNet.Validation](https://www.nuget.org/packages/JSdotNet.Validation) | 1.0.23 | Job Schepers | Surfaces JSdotNet.Domain rules as Microsoft.Extensions.Validation attributes ke… |
| 2026-12-19 15:23:00 | [JSdotNet.Validation.Blazor](https://www.nuget.org/packages/JSdotNet.Validation.Blazor) | 1.0.23 | Job Schepers | Puts a JSdotNet.Domain rule's Error on a Blazor EditContext as the message of t… |
| 2026-12-19 15:35:42 | [Zaer](https://www.nuget.org/packages/Zaer) | 0.1.0 | Zaer | Zaer's API for .NET: test a website with Zaer-simulated visitors and read the r… |
| 2026-12-19 15:36:49 | [Plugin.Maui.NTokenizers](https://www.nuget.org/packages/Plugin.Maui.NTokenizers) | 1.0.0 | crwsolutions | Streaming Markdown renderer for .NET MAUI: paints AI chat answers while the tok… |
| 2026-12-19 15:43:19 | [BorrowedTorch.ConvexDecomposition](https://www.nuget.org/packages/BorrowedTorch.ConvexDecomposition) | 0.1.0 | Vladyslav Pysarenko | Concave shapes split into convex pieces, for physics engines that collide conve… |
| 2026-12-19 15:46:01 | [sparreio.Orleans.TypedGrainKeys](https://www.nuget.org/packages/sparreio.Orleans.TypedGrainKeys) | 0.1.3-alpha | Christian Sparre | Strongly typed, composite string grain keys for Microsoft Orleans. Declare a ke… |
| 2026-12-19 15:47:09 | [DotCraft.AppServer](https://www.nuget.org/packages/DotCraft.AppServer) | 0.21.0 | DotHarness | Reusable AppServer JSON-RPC transport, protocol projection, and WebSocket host… |
| 2026-12-19 15:49:58 | [Chaos.Mongo.GridFS](https://www.nuget.org/packages/Chaos.Mongo.GridFS) | 1.0.0 | Christian Flessa | GridFS extension for Chaos.Mongo with typed metadata, generic file IDs and full… |
| 2026-12-19 15:53:19 | [FakeMail](https://www.nuget.org/packages/FakeMail) | 0.1.0-alpha | niccololepri | A local mail service for testing: named addresses, each with an inbox and an ou… |
| 2026-12-19 15:59:10 | [sports-mcp](https://www.nuget.org/packages/sports-mcp) | 1.0.1 | justinmstuart | MCP server that lets AI assistants fetch live sports scores, schedules, and res… |
| 2026-12-19 16:11:10 | [Uia.Xpath](https://www.nuget.org/packages/Uia.Xpath) | 2026.12.17.1 | G4™ API Community | Query live Windows UI Automation trees with XPath 3.1. Find native UIA elements… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
