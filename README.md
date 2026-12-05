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

## Latest list — 2026-12-05 16:22 UTC

New packages created between 2026-12-05 15:22 UTC and 2026-12-05 16:22 UTC.

[Full CSV](data/new-nuget-packages-2026-12-05T16-22-51-01356Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-05 15:22:47 | [FlowRate.Client.WebSockets](https://www.nuget.org/packages/FlowRate.Client.WebSockets) | 0.1.0-preview | puffer-bit | The WebSocket connection of the FlowRate client. |
| 2026-12-05 15:23:50 | [MetaPonder.SharpKit](https://www.nuget.org/packages/MetaPonder.SharpKit) | 1.0.0 | MetaPonder | A reusable .NET library providing database helpers, security middleware, respon… |
| 2026-12-05 15:25:07 | [FlowRate.Client.GStreamer.Runtime.win-x64](https://www.nuget.org/packages/FlowRate.Client.GStreamer.Runtime.win-x64) | 1.28.7 | puffer-bit | The GStreamer runtime of the FlowRate client for win-x64, put next to the execu… |
| 2026-12-05 15:25:10 | [FlowRate.Client.Core](https://www.nuget.org/packages/FlowRate.Client.Core) | 0.1.0-preview | puffer-bit | Domain models, media settings and media primitives of the FlowRate client. |
| 2026-12-05 15:25:21 | [FlowRate.Client.LibWebRTC](https://www.nuget.org/packages/FlowRate.Client.LibWebRTC) | 0.1.0-preview | puffer-bit | The libwebrtc voice and video transport of the FlowRate client, with the native… |
| 2026-12-05 15:25:22 | [FlowRate.Shared.Core](https://www.nuget.org/packages/FlowRate.Shared.Core) | 0.1.0-preview | puffer-bit | The FlowRate protocol shared by the server and the client: messages, models, pe… |
| 2026-12-05 15:25:23 | [FlowRate.Client.Images](https://www.nuget.org/packages/FlowRate.Client.Images) | 0.1.0-preview | puffer-bit | Images of FlowRate through SkiaSharp, as the desktop client makes them: compres… |
| 2026-12-05 15:25:24 | [FlowRate.Client.Api](https://www.nuget.org/packages/FlowRate.Client.Api) | 0.1.0-preview | puffer-bit | The FlowRate server API over the protocol: requests, responses, heartbeat and s… |
| 2026-12-05 15:25:24 | [FlowRate.Client](https://www.nuget.org/packages/FlowRate.Client) | 0.1.0-preview | puffer-bit | Everything to build a FlowRate client without the interface, such as a bot: the… |
| 2026-12-05 15:25:25 | [FlowRate.Client.Platform](https://www.nuget.org/packages/FlowRate.Client.Platform) | 0.1.0-preview | puffer-bit | Operating-system helpers of the FlowRate client libraries: native environment v… |
| 2026-12-05 15:25:26 | [FlowRate.Client.Hosting](https://www.nuget.org/packages/FlowRate.Client.Hosting) | 0.1.0-preview | puffer-bit | The entry point of a FlowRate host such as a bot: AddFlowRateClient, its state… |
| 2026-12-05 15:25:28 | [FlowRate.Client.GStreamer.Runtime.linux-x64](https://www.nuget.org/packages/FlowRate.Client.GStreamer.Runtime.linux-x64) | 1.28.7 | puffer-bit | The GStreamer runtime of the FlowRate client for linux-x64, put next to the exe… |
| 2026-12-05 15:25:28 | [FlowRate.Client.WebRTC](https://www.nuget.org/packages/FlowRate.Client.WebRTC) | 0.1.0-preview | puffer-bit | WebRTC negotiation shared by the FlowRate client transports. |
| 2026-12-05 15:25:30 | [FlowRate.Client.GStreamer.Runtime.osx-arm64](https://www.nuget.org/packages/FlowRate.Client.GStreamer.Runtime.osx-arm64) | 1.28.7 | puffer-bit | The GStreamer runtime of the FlowRate client for osx-arm64, put next to the exe… |
| 2026-12-05 15:25:31 | [FlowRate.Client.Application](https://www.nuget.org/packages/FlowRate.Client.Application) | 0.1.0-preview | puffer-bit | Coordinator and session workflows of the FlowRate client, and the ports a host… |
| 2026-12-05 15:25:32 | [FlowRate.Client.GStreamer](https://www.nuget.org/packages/FlowRate.Client.GStreamer) | 0.1.0-preview | puffer-bit | Audio and video of the FlowRate client through GStreamer: the runtime of the cl… |
| 2026-12-05 15:50:23 | [Forkbase](https://www.nuget.org/packages/Forkbase) | 0.8.1 | 2090 Labs | Forkbase for .NET: agents' runs (a world per run, propose, review), jobs, chat… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
