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

## Latest list — 2026-12-15 22:21 UTC

New packages created between 2026-12-15 21:20 UTC and 2026-12-15 22:21 UTC.

[Full CSV](data/new-nuget-packages-2026-12-15T22-21-09-21033Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-15 21:21:03 | [PeachBrackets.Scripting](https://www.nuget.org/packages/PeachBrackets.Scripting) | 0.10.2 | PeachBrackets.Scripting | Opt-in JavaScript for PeachBrackets, run by the Jint interpreter: a DOM, events… |
| 2026-12-15 21:21:05 | [PeachBrackets.Media.GStreamer](https://www.nuget.org/packages/PeachBrackets.Media.GStreamer) | 0.10.2 | PeachBrackets.Media.GStreamer | A GStreamer media provider for PeachBrackets: the audio and video of an HTML do… |
| 2026-12-15 21:21:06 | [PeachBrackets.Media.MediaFoundation](https://www.nuget.org/packages/PeachBrackets.Media.MediaFoundation) | 0.10.2 | PeachBrackets.Media.MediaFoun… | A Media Foundation media provider for PeachBrackets that works from any .NET pr… |
| 2026-12-15 21:21:08 | [PeachBrackets.Media.Platform](https://www.nuget.org/packages/PeachBrackets.Media.Platform) | 0.10.2 | PeachBrackets.Media.Platform | The media provider for the platform PeachBrackets runs on: one call picks the d… |
| 2026-12-15 21:24:00 | [DiyDevExpress.Xpf.BarisControl](https://www.nuget.org/packages/DiyDevExpress.Xpf.BarisControl) | 23.1.3 | Cherry.Net | Baris WPF/WinForms 控件库（K3Controller） |
| 2026-12-15 21:30:17 | [PeachBrackets.Media.Android](https://www.nuget.org/packages/PeachBrackets.Media.Android) | 0.10.2 | PeachBrackets.Media.Android | An Android media provider for PeachBrackets: the audio and video of an HTML doc… |
| 2026-12-15 21:31:30 | [PeachBrackets.Media.Windows](https://www.nuget.org/packages/PeachBrackets.Media.Windows) | 0.10.2 | PeachBrackets.Media.Windows | A Windows media provider for PeachBrackets: the audio and video of an HTML docu… |
| 2026-12-15 21:36:44 | [DemaConsulting.SbomMark](https://www.nuget.org/packages/DemaConsulting.SbomMark) | 0.1.0 | DEMA Consulting | Core library of SbomMark: the shared engine that generates CycloneDX and SPDX s… |
| 2026-12-15 21:36:44 | [DemaConsulting.SbomMark.MSBuild](https://www.nuget.org/packages/DemaConsulting.SbomMark.MSBuild) | 0.1.0 | DEMA Consulting | MSBuild extension of SbomMark: generates CycloneDX and SPDX software bills of m… |
| 2026-12-15 21:36:45 | [DemaConsulting.SbomMark.Tool](https://www.nuget.org/packages/DemaConsulting.SbomMark.Tool) | 0.1.0 | DEMA Consulting | Command-line tool of SbomMark: generates, reports on, and checks CycloneDX and… |
| 2026-12-15 21:37:14 | [Limbo.Umbraco.Christmas](https://www.nuget.org/packages/Limbo.Umbraco.Christmas) | 19.0.0 | Anders Bjerner | Christmas decorations for Umbraco. |
| 2026-12-15 21:41:43 | [Cratis.Showrunner.Watchdog.Contracts](https://www.nuget.org/packages/Cratis.Showrunner.Watchdog.Contracts) | 4.4.0 | Cratis | The public event contracts of the Showrunner watchdog: the facts published when… |
| 2026-12-15 21:43:32 | [PeachBrackets.Media.Apple](https://www.nuget.org/packages/PeachBrackets.Media.Apple) | 0.10.2 | PeachBrackets.Media.Apple | An Apple media provider for PeachBrackets: the audio and video of an HTML docum… |
| 2026-12-15 21:44:36 | [Umbraco.Community.Postmark](https://www.nuget.org/packages/Umbraco.Community.Postmark) | 17.0.0 | Yoyo | Sends Umbraco emails through the Postmark API. |
| 2026-12-15 22:05:51 | [Patchbay.Eiscp](https://www.nuget.org/packages/Patchbay.Eiscp) | 1.0.0 | leberkas-org | Akka.Streams-based eISCP client for Onkyo, Integra, and Pioneer AV receivers |
| 2026-12-15 22:06:28 | [BorrowedTorch.Procedural](https://www.nuget.org/packages/BorrowedTorch.Procedural) | 0.1.0 | Vladyslav Pysarenko | Procedural props for seeded worlds: a kit of parts that snap together at named… |
| 2026-12-15 22:07:31 | [Azure.Bicep.Testing.Framework](https://www.nuget.org/packages/Azure.Bicep.Testing.Framework) | 0.50.24 | Microsoft | Test Bicep infrastructure with evaluated snapshots of resources and outputs. In… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
