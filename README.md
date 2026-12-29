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

## Latest list — 2026-12-29 01:19 UTC

New packages created between 2026-12-29 00:18 UTC and 2026-12-29 01:19 UTC.

[Full CSV](data/new-nuget-packages-2026-12-29T01-19-18-486112Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-29 00:24:29 | [Moedim.ACA.Sessions.Agents](https://www.nuget.org/packages/Moedim.ACA.Sessions.Agents) | 1.2.0-preview | kdcllc | Preview. Microsoft Agent Framework tools (ExecuteCode, ListFiles) that give AI… |
| 2026-12-29 00:25:24 | [AgredoApplication.Nearby](https://www.nuget.org/packages/AgredoApplication.Nearby) | 0.1.0 | Agredo | Finds other devices in the same network, pairs with them and exchanges data ove… |
| 2026-12-29 00:25:25 | [AgredoApplication.Maui.Nearby](https://www.nuget.org/packages/AgredoApplication.Maui.Nearby) | 0.1.0 | Agredo | Finds other devices with the same app in the network, pairs with them and excha… |
| 2026-12-29 00:30:13 | [Hkmast.Engine](https://www.nuget.org/packages/Hkmast.Engine) | 0.6.0 | Cory Maass | Hidden Key Model and Schema Tool (hkmast) as a library: build a PostgreSQL sche… |
| 2026-12-29 00:30:15 | [hkmast](https://www.nuget.org/packages/hkmast) | 0.6.0 | Cory Maass | Hidden Key Model and Schema Tool: a PostgreSQL database project compiler that b… |
| 2026-12-29 00:39:55 | [Transcriptyt.Client](https://www.nuget.org/packages/Transcriptyt.Client) | 0.1.0 | Transcriptyt | YouTube transcripts from your own machine, with an opt-in fallback to the Trans… |
| 2026-12-29 00:44:05 | [FSharp.Wasm.Server.Api](https://www.nuget.org/packages/FSharp.Wasm.Server.Api) | 0.2.5-preview | The fsharp-wasm contributors | Typed APIs (FSharp.Wasm.Api) on the portable server layer: dispatch of a reques… |
| 2026-12-29 00:44:05 | [FSharp.Wasm.Server.Graph](https://www.nuget.org/packages/FSharp.Wasm.Server.Graph) | 0.2.5-preview | The fsharp-wasm contributors | The patches of the data layer (FSharp.Wasm.Graph) over Ghost, replicas of a doc… |
| 2026-12-29 00:44:06 | [FSharp.Wasm.Server.Host](https://www.nuget.org/packages/FSharp.Wasm.Server.Host) | 0.2.5-preview | The fsharp-wasm contributors | What a module that runs on a host of fsharp-wasm-edge needs of it: the imports,… |
| 2026-12-29 00:44:06 | [FSharp.Wasm.Server](https://www.nuget.org/packages/FSharp.Wasm.Server) | 0.2.5-preview | The fsharp-wasm contributors | The portable layer of backend modules: HTTP types and the GGBP wire format. Run… |
| 2026-12-29 00:57:02 | [Eternet.Coordination.Contracts](https://www.nuget.org/packages/Eternet.Coordination.Contracts) | 1.1.0 | Eternet.Coordination.Contracts | Package Description |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
