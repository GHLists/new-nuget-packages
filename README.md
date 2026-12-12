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

## Latest list — 2026-12-12 18:21 UTC

New packages created between 2026-12-12 17:22 UTC and 2026-12-12 18:21 UTC.

[Full CSV](data/new-nuget-packages-2026-12-12T18-21-42-878164Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-12 17:25:13 | [AgentKit.Embeddings](https://www.nuget.org/packages/AgentKit.Embeddings) | 0.1.21 | Lenka Scherfel | The OpenAI-compatible embeddings call (OpenAI, Qwen through DashScope, local se… |
| 2026-12-12 17:32:17 | [Atomtick.ZConfiguration](https://www.nuget.org/packages/Atomtick.ZConfiguration) | 2026.12.12 | atomtick | A class library for high-performance read and write configuration based on XML. |
| 2026-12-12 17:36:42 | [Lotfi](https://www.nuget.org/packages/Lotfi) | 0.1.0 | Qorion | Exact fuzzy logic for modern .NET, Unity and Unreal. Mamdani, Sugeno and Tsukam… |
| 2026-12-12 17:54:13 | [Monitorio.Sdk](https://www.nuget.org/packages/Monitorio.Sdk) | 2.2.0 | Monitor.io | Official Monitor.io .NET library: job monitoring, telemetry pings, error tracki… |
| 2026-12-12 17:54:14 | [Monitorio.Sdk.AspNetCore](https://www.nuget.org/packages/Monitorio.Sdk.AspNetCore) | 2.2.0 | Monitor.io | Official Monitor.io ASP.NET Core integration: unhandled request exception captu… |
| 2026-12-12 17:54:14 | [Monitorio.Sdk.Serilog](https://www.nuget.org/packages/Monitorio.Sdk.Serilog) | 2.2.0 | Monitor.io | Official Monitor.io Serilog sink: captures Serilog errors as Monitor.io events… |
| 2026-12-12 18:02:39 | [Instancium.Scrubber](https://www.nuget.org/packages/Instancium.Scrubber) | 1.0.0 | Instancium | Zero-AI, country-agnostic deterministic secret and PII scrubbing library for .N… |
| 2026-12-12 18:02:59 | [ApeFree.MixP2P](https://www.nuget.org/packages/ApeFree.MixP2P) | 1.1.0.61213 | GuijieLi | A lightweight and resilient WebRTC P2P communication library with MQTT-based si… |
| 2026-12-12 18:03:02 | [ApeFree.MixP2P.BytesIO](https://www.nuget.org/packages/ApeFree.MixP2P.BytesIO) | 1.1.0.61213 | GuijieLi | STTech.BytesIO BytesClient adapter and ApeRpc transport helpers for ApeFree.Mix… |
| 2026-12-12 18:08:02 | [ApeFree.PyramidMenu.Dialogs](https://www.nuget.org/packages/ApeFree.PyramidMenu.Dialogs) | 2.1.0.61213 | GuijieLi | ApeFree.ApeDialogs specification implementation built on ApeFree.PyramidMenu, p… |
| 2026-12-12 18:11:47 | [Smolt.Modules](https://www.nuget.org/packages/Smolt.Modules) | 0.1.0 | mattchanner | The contract for Smolt modules written in .NET: reference this alone to write a… |
| 2026-12-12 18:11:48 | [Smolt.Cli](https://www.nuget.org/packages/Smolt.Cli) | 0.1.0 | mattchanner | The smolt command: run Smolt scripts and their tests, use the REPL, format scri… |
| 2026-12-12 18:11:49 | [Smolt](https://www.nuget.org/packages/Smolt) | 0.1.0 | mattchanner | Smolt, a small scripting language for .NET: run scripts in your application, gi… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
