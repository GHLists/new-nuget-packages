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

## Latest list — 2026-12-05 13:19 UTC

New packages created between 2026-12-05 12:21 UTC and 2026-12-05 13:19 UTC.

[Full CSV](data/new-nuget-packages-2026-12-05T13-19-40-564512Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-05 12:21:51 | [LingFan.Media.Apple.Shared](https://www.nuget.org/packages/LingFan.Media.Apple.Shared) | 0.2.0-alpha | MoFeng-02 | Package Description |
| 2026-12-05 12:21:58 | [LingFan.Media.GPUShare.Apple](https://www.nuget.org/packages/LingFan.Media.GPUShare.Apple) | 0.2.0-alpha | MoFeng-02 | Package Description |
| 2026-12-05 12:22:00 | [LingFan.Media.Outputs.AppleAudioUnit](https://www.nuget.org/packages/LingFan.Media.Outputs.AppleAudioUnit) | 0.2.0-alpha | MoFeng-02 | Package Description |
| 2026-12-05 12:22:03 | [LingFan.Media.Outputs.AvAudioEngine](https://www.nuget.org/packages/LingFan.Media.Outputs.AvAudioEngine) | 0.2.0-alpha | MoFeng-02 | Package Description |
| 2026-12-05 12:22:06 | [LingFan.Media.Outputs.CoreAudio](https://www.nuget.org/packages/LingFan.Media.Outputs.CoreAudio) | 0.2.0-alpha | MoFeng-02 | Package Description |
| 2026-12-05 12:22:09 | [LingFan.Media.Presenters.Metal](https://www.nuget.org/packages/LingFan.Media.Presenters.Metal) | 0.2.0-alpha | MoFeng-02 | Package Description |
| 2026-12-05 13:00:26 | [Davixlabs.H2I](https://www.nuget.org/packages/Davixlabs.H2I) | 1.2.1 | Davix Labs | Official .NET SDK for the Davix H2I API: images, PDFs, documents, data and AI t… |
| 2026-12-05 13:00:44 | [CodeFundi.Dispersl.Sdk](https://www.nuget.org/packages/CodeFundi.Dispersl.Sdk) | 0.1.0 | CodeFundi | Dispersl agent SDK for .NET and Unity. |
| 2026-12-05 13:05:40 | [NetWasm.Browser](https://www.nuget.org/packages/NetWasm.Browser) | 0.16.1 | Zion Sati | Browser APIs for NetWasm apps, in idiomatic C#: no HttpClient, pay only for wha… |
| 2026-12-05 13:05:45 | [NetWasm.Browser.Testing](https://www.nuget.org/packages/NetWasm.Browser.Testing) | 0.16.1 | Zion Sati | Fakes for NetWasm.Browser (fetch, clipboard, storage, IndexedDB, environment, f… |
| 2026-12-05 13:11:00 | [PriceBell](https://www.nuget.org/packages/PriceBell) | 0.1.0 | PriceBell | Official .NET SDK for the PriceBell Google Shopping price tracking API. |
| 2026-12-05 13:11:08 | [OhSpotted](https://www.nuget.org/packages/OhSpotted) | 0.1.0 | OhSpotted | Official .NET SDK for the OhSpotted LinkedIn change tracking API. |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
