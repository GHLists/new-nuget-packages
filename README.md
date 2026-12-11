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

## Latest list — 2026-12-11 15:18 UTC

New packages created between 2026-12-11 14:22 UTC and 2026-12-11 15:18 UTC.

[Full CSV](data/new-nuget-packages-2026-12-11T15-18-58-340665Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-11 14:40:39 | [Stremio.Node.Tizen](https://www.nuget.org/packages/Stremio.Node.Tizen) | 18.20.8.2 | Stremio | Node runtime for Tizen. |
| 2026-12-11 14:44:26 | [critterstack](https://www.nuget.org/packages/critterstack) | 1.0.0 | Jeremy D. Miller | critterstack: AI agent coordination for the Critter Stack. Cross-repo dependenc… |
| 2026-12-11 14:47:14 | [ItCompiles.Blazor](https://www.nuget.org/packages/ItCompiles.Blazor) | 1.0.0 | Paradox | Package Description |
| 2026-12-11 14:47:26 | [BrukerSprRemoteAPI.Client](https://www.nuget.org/packages/BrukerSprRemoteAPI.Client) | 1.0.1 | BrukerSprRemoteAPI.Client | Package Description |
| 2026-12-11 14:47:28 | [BrukerSprRemoteAPI](https://www.nuget.org/packages/BrukerSprRemoteAPI) | 1.0.1 | BrukerSprRemoteAPI | Package Description |
| 2026-12-11 14:50:33 | [Arazor.Templates](https://www.nuget.org/packages/Arazor.Templates) | 0.3.0 | fanglin | dotnet new templates for Arazor: dotnet new arazor is a desktop application who… |
| 2026-12-11 14:53:27 | [ANcpLua.Ward](https://www.nuget.org/packages/ANcpLua.Ward) | 0.1.0 | Alexander Nachtmann | Roslyn rules for code that coding agents write: swallowed failures, discarded r… |
| 2026-12-11 14:53:28 | [ANcpLua.Ward.Cli](https://www.nuget.org/packages/ANcpLua.Ward.Cli) | 0.1.0 | Alexander Nachtmann | `ward`: the rules of the ANcpLua.Ward analyzers for coding agents. `ward brief`… |
| 2026-12-11 14:57:51 | [OpenEphys.EphysVisualization.Design](https://www.nuget.org/packages/OpenEphys.EphysVisualization.Design) | 0.1.0 | Open Ephys | GPU-drawn GUI elements for multichannel electrophysiology in Bonsai. |
| 2026-12-11 15:05:14 | [MiniResp](https://www.nuget.org/packages/MiniResp) | 0.1.0 | azevedo1z | An in-process RESP2 test server for .NET: fake clock, direct state access, comm… |
| 2026-12-11 15:05:15 | [MiniResp.StackExchangeRedis](https://www.nuget.org/packages/MiniResp.StackExchangeRedis) | 0.1.0 | azevedo1z | Connects StackExchange.Redis to a MiniResp test server through an in-memory str… |
| 2026-12-11 15:09:18 | [Flywheel](https://www.nuget.org/packages/Flywheel) | 0.1.0 | Willem Meints | Inertia.js v3 server-side adapter for ASP.NET Core minimal APIs and MVC. |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
