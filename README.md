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

## Latest list — 2026-12-13 10:18 UTC

New packages created between 2026-12-13 09:20 UTC and 2026-12-13 10:18 UTC.

[Full CSV](data/new-nuget-packages-2026-12-13T10-18-54-619834Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-13 09:20:30 | [RDFSharp.Extensions.AmazonDynamo](https://www.nuget.org/packages/RDFSharp.Extensions.AmazonDynamo) | 4.2.0 | Marco De Salvo | RDFSharp extensions for storage and query of RDF data on Amazon DynamoDB |
| 2026-12-13 09:28:45 | [BlazorA2UI.Agent](https://www.nuget.org/packages/BlazorA2UI.Agent) | 1.0.0 | Mohsen Esmailpour | Agent-side helpers for A2UI v1.0: typed component builders for the basic catalo… |
| 2026-12-13 09:28:45 | [BlazorA2UI](https://www.nuget.org/packages/BlazorA2UI) | 1.0.0 | Mohsen Esmailpour | Blazor components for A2UI v1.0: renders agent-generated surfaces with native R… |
| 2026-12-13 09:28:46 | [BlazorA2UI.Agent.AspNetCore](https://www.nuget.org/packages/BlazorA2UI.Agent.AspNetCore) | 1.0.0 | Mohsen Esmailpour | An ASP.NET Core endpoint for A2UI v1.0 agents: it receives the renderer's messa… |
| 2026-12-13 09:28:46 | [BlazorA2UI.Core](https://www.nuget.org/packages/BlazorA2UI.Core) | 1.0.0 | Mohsen Esmailpour | UI-framework-agnostic A2UI v1.0 renderer core for .NET: message processing, dat… |
| 2026-12-13 09:37:39 | [IronHive.Host.AspNetCore](https://www.nuget.org/packages/IronHive.Host.AspNetCore) | 0.91.0 | iyulab | IronHive Host AspNetCore - maps an agent route into an ASP.NET Core app for a b… |
| 2026-12-13 09:38:42 | [ScriptFoundry.ContextSource](https://www.nuget.org/packages/ScriptFoundry.ContextSource) | 0.5.0 | Federico Alterio | Writes the C# source of a ScriptFoundry script context from a description of it… |
| 2026-12-13 09:39:48 | [AIKernel.Contracts.Video](https://www.nuget.org/packages/AIKernel.Contracts.Video) | 0.4.1 | Takuya Sogawa | Video generation requests and results using operator-registered models. |
| 2026-12-13 09:40:49 | [theSTRIDEsPath.thePropertyBag](https://www.nuget.org/packages/theSTRIDEsPath.thePropertyBag) | 0.26.347.939 | the STRIDEs Path by Juergen P… | A simple Proeprty Bag Class. |
| 2026-12-13 09:43:07 | [Saraff.Tiff.Compression.Ccitt](https://www.nuget.org/packages/Saraff.Tiff.Compression.Ccitt) | 2.2.0 | SARAFF SOFTWARE | CCITT RLE/RLEW, Group 3, and Group 4 compression codecs for Saraff.Tiff. |
| 2026-12-13 09:48:08 | [WolfSodium](https://www.nuget.org/packages/WolfSodium) | 0.0.1 | Chew Lik Hern | Hardened modified wolfssl for C# |
| 2026-12-13 10:04:04 | [D2Phap.SusanooUI](https://www.nuget.org/packages/D2Phap.SusanooUI) | 0.1.1213 | Duong Dieu Phap | Controls, styles and design tokens for Avalonia 12 desktop apps, built on the S… |
| 2026-12-13 10:04:05 | [D2Phap.SusanooUI.Showcase](https://www.nuget.org/packages/D2Phap.SusanooUI.Showcase) | 0.1.1213 | Duong Dieu Phap | Gallery building blocks for Susanoo UI apps: sections, state pins, the 8-pt gri… |
| 2026-12-13 10:04:12 | [KeelMatrix.Ucum](https://www.nuget.org/packages/KeelMatrix.Ucum) | 0.1.0 | KeelMatrix | Validate supported UCUM unit pairs and convert bounded numeric batches locally… |
| 2026-12-13 10:06:03 | [KeelMatrix.RData](https://www.nuget.org/packages/KeelMatrix.RData) | 0.1.0 | KeelMatrix | Read supported RDS and RData datasets into typed .NET values without installing… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
