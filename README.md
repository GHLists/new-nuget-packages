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

## Latest list — 2026-12-11 14:22 UTC

New packages created between 2026-12-11 13:19 UTC and 2026-12-11 14:22 UTC.

[Full CSV](data/new-nuget-packages-2026-12-11T14-22-09-431786Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-11 13:20:00 | [InterleavedBinaryJson](https://www.nuget.org/packages/InterleavedBinaryJson) | 0.0.1 | InterleavedBinaryJson | A serializer that writes JSON and binary payloads as interleaved stream segment… |
| 2026-12-11 13:21:21 | [McLauncher.Download](https://www.nuget.org/packages/McLauncher.Download) | 2.0.0 | 你的名字 | Minecraft 启动器通用下载引擎：镜像降级、主机健康冷却、断点续传、SHA1 校验、分块并发下载。不依赖 WPF。 |
| 2026-12-11 13:22:15 | [Stremio.Icons.Tizen](https://www.nuget.org/packages/Stremio.Icons.Tizen) | 5.20.0 | Stremio | Icon set for Stremio Tizen client. Icons are installed into the TPK's res/icons… |
| 2026-12-11 13:28:49 | [MavLinkSharp.Generators](https://www.nuget.org/packages/MavLinkSharp.Generators) | 2.0.0 | TekLot | Roslyn source generator for MavLinkSharp that produces AOT-safe, zero-reflectio… |
| 2026-12-11 13:33:47 | [Oscova.Agents.Plugins.DeepSeek](https://www.nuget.org/packages/Oscova.Agents.Plugins.DeepSeek) | 2.0.0 | Oscova | DeepSeek speech recognition and synthesis for Oscova Agents, using a saved Deep… |
| 2026-12-11 13:34:00 | [Oscova.Agents.Plugins.LiveVoice](https://www.nuget.org/packages/Oscova.Agents.Plugins.LiveVoice) | 2.0.0 | Oscova | Local wake detection and interruptible voice conversations for Oscova Agents. |
| 2026-12-11 13:38:23 | [Nethermind.Libp2p.Channels](https://www.nuget.org/packages/Nethermind.Libp2p.Channels) | 1.2.3 | Nethermind | Asynchronous byte channels with reference-counted buffer ownership |
| 2026-12-11 13:45:04 | [Decerno.DotnetMetrics](https://www.nuget.org/packages/Decerno.DotnetMetrics) | 0.1.0 | DotnetMetrics | Code metrics for C#, F# and Visual Basic: complexity, Halstead, maintainability… |
| 2026-12-11 13:48:43 | [Xui.Graphics.Rasterization](https://www.nuget.org/packages/Xui.Graphics.Rasterization) | 0.0.374-alpha | Xui Apps | Package Description |
| 2026-12-11 13:48:44 | [Xui.Graphics.Tessellation](https://www.nuget.org/packages/Xui.Graphics.Tessellation) | 0.0.374-alpha | Xui Apps | Package Description |
| 2026-12-11 13:51:12 | [NwUi.Server](https://www.nuget.org/packages/NwUi.Server) | 0.21.0 | NetWasm.UI contributors | Preview: server-side rendering for NetWasm.UI. Renders a component tree to HTML… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
