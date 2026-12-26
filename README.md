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

## Latest list — 2026-12-26 05:20 UTC

New packages created between 2026-12-26 04:22 UTC and 2026-12-26 05:20 UTC.

[Full CSV](data/new-nuget-packages-2026-12-26T05-20-29-253142Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-26 04:34:20 | [DylansTechStack.Pro.Realtime](https://www.nuget.org/packages/DylansTechStack.Pro.Realtime) | 0.78.0 | Dylan Snel | The changes of aggregates with [Realtime]: which object was added, changed or r… |
| 2026-12-26 04:34:22 | [DylansTechStack.Pro.Realtime.EntityFramework](https://www.nuget.org/packages/DylansTechStack.Pro.Realtime.EntityFramework) | 0.78.0 | Dylan Snel | Writes a change for every save of an aggregate with [Realtime], in the transact… |
| 2026-12-26 04:34:32 | [DylansTechStack.Pro.Communication.Expo](https://www.nuget.org/packages/DylansTechStack.Pro.Communication.Expo) | 0.78.0 | Dylan Snel | Sends the push messages of Communication to apps on phones through the push ser… |
| 2026-12-26 04:37:28 | [HXR.Extensions.Configuration.LaunchDarkly](https://www.nuget.org/packages/HXR.Extensions.Configuration.LaunchDarkly) | 0.1.0 | Harley Rossetto | A .NET configuration provider backed by LaunchDarkly feature flags, with typed… |
| 2026-12-26 05:01:12 | [HaishinKit](https://www.nuget.org/packages/HaishinKit) | 0.1.0 | HaishinKit | Live audio and video mixing, streaming, playback and recording for desktop .NET. |
| 2026-12-26 05:01:14 | [HaishinKit.Codecs.Aom](https://www.nuget.org/packages/HaishinKit.Codecs.Aom) | 0.1.0 | HaishinKit | AV1 software video encoding and decoding with libaom. |
| 2026-12-26 05:01:15 | [HaishinKit.Codecs.De265](https://www.nuget.org/packages/HaishinKit.Codecs.De265) | 0.1.0 | HaishinKit | Linux HEVC software decoding with libde265 for SDR and Main10 HLG playback. |
| 2026-12-26 05:01:16 | [HaishinKit.Codecs.FdkAac](https://www.nuget.org/packages/HaishinKit.Codecs.FdkAac) | 0.1.0 | HaishinKit | AAC audio support with the Fraunhofer FDK AAC library. |
| 2026-12-26 05:01:18 | [HaishinKit.Codecs.OpenH264](https://www.nuget.org/packages/HaishinKit.Codecs.OpenH264) | 0.1.0 | HaishinKit | H.264 software video support on Linux with OpenH264. |
| 2026-12-26 05:01:19 | [HaishinKit.Codecs.Opus](https://www.nuget.org/packages/HaishinKit.Codecs.Opus) | 0.1.0 | HaishinKit | Opus audio encoding and decoding with libopus. |
| 2026-12-26 05:01:20 | [HaishinKit.Codecs.Vpx](https://www.nuget.org/packages/HaishinKit.Codecs.Vpx) | 0.1.0 | HaishinKit | VP8 and VP9 software video encoding and decoding with libvpx. |
| 2026-12-26 05:01:21 | [HaishinKit.ScreenObjects.Lottie](https://www.nuget.org/packages/HaishinKit.ScreenObjects.Lottie) | 0.1.0 | HaishinKit | Lottie animation layers for HaishinKit with browser-free Skottie playback. |
| 2026-12-26 05:01:23 | [HaishinKit.ScreenObjects.Pag](https://www.nuget.org/packages/HaishinKit.ScreenObjects.Pag) | 0.1.0 | HaishinKit | PAG animation layers and frame decoding for HaishinKit. Deploy libpag separatel… |
| 2026-12-26 05:01:24 | [HaishinKit.Streaming.Rtmp](https://www.nuget.org/packages/HaishinKit.Streaming.Rtmp) | 0.1.0 | HaishinKit | RTMP, RTMPS and Enhanced RTMP publishing and playback. |
| 2026-12-26 05:01:25 | [HaishinKit.Streaming.Srt](https://www.nuget.org/packages/HaishinKit.Streaming.Srt) | 0.1.0 | HaishinKit | SRT publishing and playback with MPEG-TS in caller, listener and rendezvous mod… |
| 2026-12-26 05:01:27 | [HaishinKit.Streaming.WebRtc](https://www.nuget.org/packages/HaishinKit.Streaming.WebRtc) | 0.1.0 | HaishinKit | WHIP publishing, WHEP playback, WebRTC duplex sessions and data channels with l… |
| 2026-12-26 05:01:28 | [HaishinKit.ScreenObjects.All](https://www.nuget.org/packages/HaishinKit.ScreenObjects.All) | 0.1.0 | HaishinKit | Text, images, browser capture, PAG and Lottie layers for HaishinKit on Windows,… |
| 2026-12-26 05:01:29 | [HaishinKit.Streaming](https://www.nuget.org/packages/HaishinKit.Streaming) | 0.1.0 | HaishinKit | RTMP, SRT, WHIP, WHEP and WebRTC providers with an SRT to RTMP relay. |
| 2026-12-26 05:01:31 | [HaishinKit.Codecs](https://www.nuget.org/packages/HaishinKit.Codecs) | 0.1.0 | HaishinKit | All six HaishinKit software codec providers for audio and video. |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
