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

## Latest list — 2026-11-30 01:20 UTC

New packages created between 2026-11-30 00:20 UTC and 2026-11-30 01:20 UTC.

[Full CSV](data/new-nuget-packages-2026-11-30T01-20-15-755972Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-11-30 00:23:19 | [TossInvestSharp](https://www.nuget.org/packages/TossInvestSharp) | 0.1.0 | HanJaeJoon | Unofficial .NET client for the Toss Securities (tossinvest) Open API: OAuth tok… |
| 2026-11-30 00:29:23 | [Sufficit.Graphics.WebGpu.Native.Ktx2](https://www.nuget.org/packages/Sufficit.Graphics.WebGpu.Native.Ktx2) | 1.0.61 | Sufficit | KTX2 / Basis Universal textures (ETC1S and UASTC, BasisLZ and Zstandard superco… |
| 2026-11-30 00:39:08 | [NetWasm.Microsoft.Extensions.Diagnostics.Abstractions](https://www.nuget.org/packages/NetWasm.Microsoft.Extensions.Diagnostics.Abstractions) | 0.16.0 | Zion Sati | NetWasm port of Microsoft.Extensions.Diagnostics.Abstractions: metrics and trac… |
| 2026-11-30 00:39:14 | [NetWasm.Microsoft.Extensions.Logging.Configuration](https://www.nuget.org/packages/NetWasm.Microsoft.Extensions.Logging.Configuration) | 0.16.0 | Zion Sati | NetWasm port of Microsoft.Extensions.Logging.Configuration: logging configurati… |
| 2026-11-30 00:39:15 | [NetWasm.Microsoft.Extensions.Diagnostics](https://www.nuget.org/packages/NetWasm.Microsoft.Extensions.Diagnostics) | 0.16.0 | Zion Sati | NetWasm port of Microsoft.Extensions.Diagnostics: the default meter and activit… |
| 2026-11-30 00:39:15 | [NetWasm.Microsoft.Extensions.Logging.Debug](https://www.nuget.org/packages/NetWasm.Microsoft.Extensions.Logging.Debug) | 0.16.0 | Zion Sati | NetWasm port of Microsoft.Extensions.Logging.Debug: a logger that writes to Sys… |
| 2026-11-30 00:39:16 | [NetWasm.Microsoft.Extensions.Hosting.Abstractions](https://www.nuget.org/packages/NetWasm.Microsoft.Extensions.Hosting.Abstractions) | 0.16.0 | Zion Sati | NetWasm port of Microsoft.Extensions.Hosting.Abstractions: hosting and hosted s… |
| 2026-11-30 00:39:19 | [NetWasm.Microsoft.Extensions.Hosting](https://www.nuget.org/packages/NetWasm.Microsoft.Extensions.Hosting) | 0.16.0 | Zion Sati | NetWasm port of Microsoft.Extensions.Hosting: the generic host and its applicat… |
| 2026-11-30 00:40:29 | [LANCommander.Community.Launcher.MQTT](https://www.nuget.org/packages/LANCommander.Community.Launcher.MQTT) | 0.2.2 | LANCommander Community contri… | Generic MQTT command and state integration for the LANCommander GUI Launcher, w… |
| 2026-11-30 00:43:57 | [VL.Skia.Renderer.CrossPlatform](https://www.nuget.org/packages/VL.Skia.Renderer.CrossPlatform) | 0.1.0 | zeos | GPU-accelerated Skia windows and off-screen rendering for vvvv gamma on Windows… |
| 2026-11-30 00:58:37 | [VL.ImGui.CrossPlatform](https://www.nuget.org/packages/VL.ImGui.CrossPlatform) | 1.90.0.1 | zeos | vvvv's VL.ImGui on macOS arm64 and Linux x64/arm64: native cimgui (Dear ImGui 1… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
