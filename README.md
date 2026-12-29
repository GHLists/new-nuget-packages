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

## Latest list — 2026-12-29 14:19 UTC

New packages created between 2026-12-29 13:19 UTC and 2026-12-29 14:19 UTC.

[Full CSV](data/new-nuget-packages-2026-12-29T14-19-56-807977Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-29 13:23:59 | [Soenneker.ApeWisdom.OpenApiClientUtil](https://www.nuget.org/packages/Soenneker.ApeWisdom.OpenApiClientUtil) | 11.0.1 | Jake Soenneker | A dependency injection utility for the typed ApeWisdom client. |
| 2026-12-29 13:31:12 | [ZiggyCreatures.FusionCache.Serialization.CysharpMessagePack](https://www.nuget.org/packages/ZiggyCreatures.FusionCache.Serialization.CysharpMessagePack) | 2.11.0 | Jody Donetti | FusionCache serializer based on Cysharp's MessagePack serializer |
| 2026-12-29 13:41:43 | [BirchSeek.Umbraco](https://www.nuget.org/packages/BirchSeek.Umbraco) | 1.0.1 | BirchSeek | Receives articles from BirchSeek and saves them as Umbraco documents, with imag… |
| 2026-12-29 13:44:18 | [GoNet.Modules.K8s.Api](https://www.nuget.org/packages/GoNet.Modules.K8s.Api) | 0.34.4 | Roman Lytvyn | The Kubernetes API types for .NET (core, apps, batch, networking and the other… |
| 2026-12-29 13:58:26 | [DidComm.Mediator](https://www.nuget.org/packages/DidComm.Mediator) | 2.0.0 | Moises E Jaramillo | Mediator service for didcomm-dotnet (PRD §8b/§8c, epic #88). Coordinate Mediati… |
| 2026-12-29 13:58:49 | [DidComm.Mediator.AspNetCore](https://www.nuget.org/packages/DidComm.Mediator.AspNetCore) | 2.0.0 | Moises E Jaramillo | ASP.NET Core endpoints for the didcomm-dotnet mediator (PRD §8b/§8c, epic #88).… |
| 2026-12-29 13:59:02 | [DidComm.Mediator.Client](https://www.nuget.org/packages/DidComm.Mediator.Client) | 2.0.0 | Moises E Jaramillo | Recipient-side mediator client for didcomm-dotnet (PRD §8b/§8c, epic #88). Medi… |
| 2026-12-29 14:02:57 | [DTOMaker.MemBlox2.SrcGen](https://www.nuget.org/packages/DTOMaker.MemBlox2.SrcGen) | 3.0.156-dev | DataFac Contributors | Model-driven source generator for MemBlocks-serializable POCOs. |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
