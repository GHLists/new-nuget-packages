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

## Latest list — 2026-12-18 07:22 UTC

New packages created between 2026-12-18 06:19 UTC and 2026-12-18 07:22 UTC.

[Full CSV](data/new-nuget-packages-2026-12-18T07-22-19-450326Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-18 06:36:54 | [HyperCodecs.Managed](https://www.nuget.org/packages/HyperCodecs.Managed) | 5.0.0 | Glenn Watson and Contributors | Managed C# codecs for audio and video decoding, image reading and writing, and… |
| 2026-12-18 06:36:55 | [HyperCodecs.Platform.Android](https://www.nuget.org/packages/HyperCodecs.Platform.Android) | 5.0.0 | Glenn Watson and Contributors | AudioTrack sound output, MediaCodec hardware video decoding and Android image c… |
| 2026-12-18 06:36:56 | [HyperCodecs.Platform.Apple](https://www.nuget.org/packages/HyperCodecs.Platform.Apple) | 5.0.0 | Glenn Watson and Contributors | Audio Toolbox sound output, VideoToolbox hardware video decoding and Image I/O… |
| 2026-12-18 06:36:58 | [HyperCodecs.Platform.Mac](https://www.nuget.org/packages/HyperCodecs.Platform.Mac) | 5.0.0 | Glenn Watson and Contributors | Sound output, VideoToolbox hardware video decoding and Image I/O image codecs f… |
| 2026-12-18 06:36:59 | [HyperCodecs.Platform.MacCatalyst](https://www.nuget.org/packages/HyperCodecs.Platform.MacCatalyst) | 5.0.0 | Glenn Watson and Contributors | Sound output, VideoToolbox hardware video decoding and Image I/O image codecs f… |
| 2026-12-18 06:37:01 | [HyperCodecs.Platform.Windows](https://www.nuget.org/packages/HyperCodecs.Platform.Windows) | 5.0.0 | Glenn Watson and Contributors | WASAPI sound output, Media Foundation hardware video decoding and Windows Imagi… |
| 2026-12-18 06:37:02 | [HyperCodecs.Platform.iOS](https://www.nuget.org/packages/HyperCodecs.Platform.iOS) | 5.0.0 | Glenn Watson and Contributors | Sound output, VideoToolbox hardware video decoding and Image I/O image codecs f… |
| 2026-12-18 06:37:03 | [HyperCodecs.Platform.tvOS](https://www.nuget.org/packages/HyperCodecs.Platform.tvOS) | 5.0.0 | Glenn Watson and Contributors | Sound output, VideoToolbox hardware video decoding and Image I/O image codecs f… |
| 2026-12-18 06:54:44 | [Qsm.QTools.SqlServer](https://www.nuget.org/packages/Qsm.QTools.SqlServer) | 1.0.0 | Qassem Fard | QTools data access library for SQL Server and .NET Framework applications, with… |
| 2026-12-18 07:09:34 | [SemanticCache.Extensions.AI](https://www.nuget.org/packages/SemanticCache.Extensions.AI) | 0.1.0 | Abhishek | Semantic response cache for Microsoft.Extensions.AI IChatClient. Returns a cach… |
| 2026-12-18 07:09:55 | [OurOwn.Captcha](https://www.nuget.org/packages/OurOwn.Captcha) | 0.6.8 | CTNS | OurOwn Captcha - a self-hosted picture and audio captcha for ASP.NET Core on .N… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
