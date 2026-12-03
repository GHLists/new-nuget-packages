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

## Latest list — 2026-12-03 05:22 UTC

New packages created between 2026-12-03 04:21 UTC and 2026-12-03 05:22 UTC.

[Full CSV](data/new-nuget-packages-2026-12-03T05-22-00-642656Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-03 04:25:30 | [BoingNetwork.Sdk](https://www.nuget.org/packages/BoingNetwork.Sdk) | 0.1.0 | Boing Network | Boing Network SDK for C# (Unity, Godot, .NET game servers): Ed25519 keys and wa… |
| 2026-12-03 04:36:03 | [ApkDownloadGuide.SafeApks](https://www.nuget.org/packages/ApkDownloadGuide.SafeApks) | 1.0.0 | Clicksoft | A short guide to downloading APKs safely, with a tiny URL verifier helper that… |
| 2026-12-03 04:36:37 | [ApkDownloadGuide.SeraApks](https://www.nuget.org/packages/ApkDownloadGuide.SeraApks) | 1.0.0 | Clicksoft | A short guide to downloading APKs safely, with a tiny URL verifier helper that… |
| 2026-12-03 04:46:08 | [ApkDownloadGuide.BdApks](https://www.nuget.org/packages/ApkDownloadGuide.BdApks) | 1.0.0 | Clicksoft | A short guide to downloading APKs safely, with a tiny URL verifier helper that… |
| 2026-12-03 04:50:46 | [Ish.Harness.AspNetCore](https://www.nuget.org/packages/Ish.Harness.AspNetCore) | 0.1.0 | ISH Contributors | Optional ASP.NET Core HTTP server adapter for the ISH .NET SDK. |
| 2026-12-03 04:57:51 | [BFC.WaveForms.Design](https://www.nuget.org/packages/BFC.WaveForms.Design) | 0.1.0-dev0 | Bruno F. Cruz | Visualizers and interactive panels for BFC.WaveForms (Dear ImGui / ImPlot). Not… |
| 2026-12-03 04:57:52 | [BFC.WaveForms](https://www.nuget.org/packages/BFC.WaveForms) | 0.1.0-dev0 | Bruno F. Cruz | Unofficial Bonsai operators for Digilent WaveForms devices (Analog Discovery an… |
| 2026-12-03 04:57:53 | [WaveForms.Net](https://www.nuget.org/packages/WaveForms.Net) | 0.1.0-dev0 | Bruno F. Cruz | Unofficial .NET wrapper for the Digilent WaveForms SDK (dwf). Requires WaveForm… |
| 2026-12-03 05:10:07 | [NuStreamDocs.Analytics](https://www.nuget.org/packages/NuStreamDocs.Analytics) | 1.21.0 | Glenn Watson and Contributors | Add Cloudflare Web Analytics, Google Analytics, Plausible, Umami or Fathom to e… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
