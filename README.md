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

## Latest list — 2026-12-05 15:22 UTC

New packages created between 2026-12-05 14:22 UTC and 2026-12-05 15:22 UTC.

[Full CSV](data/new-nuget-packages-2026-12-05T15-22-42-88867Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-05 14:30:12 | [Alm4Dataverse.PowerPlatformToolBox.SetupWorker](https://www.nuget.org/packages/Alm4Dataverse.PowerPlatformToolBox.SetupWorker) | 1.0.0 | ALM4Dataverse | Launches the ALM4Dataverse setup script for the Power Platform ToolBox ALM4Data… |
| 2026-12-05 14:31:04 | [TestForge.Retry](https://www.nuget.org/packages/TestForge.Retry) | 1.0.0 | taja01 | Lightweight retry and polling utilities for synchronous and asynchronous operat… |
| 2026-12-05 14:34:59 | [Abstractions.Build.Npm](https://www.nuget.org/packages/Abstractions.Build.Npm) | 1.0.0 | Abstractions AS | Builds a project's JavaScript bundle with npm once per build, and packs what it… |
| 2026-12-05 14:51:53 | [Superslice](https://www.nuget.org/packages/Superslice) | 0.1.0 | Superslice | Official .NET library for the Superslice API: slice 3D models on the real Bambu… |
| 2026-12-05 14:54:00 | [StreamNest.Core](https://www.nuget.org/packages/StreamNest.Core) | 0.1.0 | Armen Kirakosyan | Shared download models and file processing for StreamNest. |
| 2026-12-05 14:54:18 | [StreamNest.Audio](https://www.nuget.org/packages/StreamNest.Audio) | 0.1.0 | Armen Kirakosyan | Inspect audio qualities and download audio from YouTube in .NET. |
| 2026-12-05 14:54:37 | [StreamNest.Video](https://www.nuget.org/packages/StreamNest.Video) | 0.1.0 | Armen Kirakosyan | Inspect video qualities and download video with sound from YouTube in .NET. |
| 2026-12-05 14:57:02 | [AdminKit.StoreBilling](https://www.nuget.org/packages/AdminKit.StoreBilling) | 0.2.0 | AdminKit contributors | Subscriptions module for AdminKit: the admin UI over StoreBilling.Entitlements… |
| 2026-12-05 15:01:56 | [Arc56.Generated.AlgoNode.nodely-updater](https://www.nuget.org/packages/Arc56.Generated.AlgoNode.nodely-updater) | 1.0.1.2026120514 | AlgoNode | Generated ARC-56 Algorand smart-contract clients for AlgoNode/nodely-updater. |
| 2026-12-05 15:04:46 | [Quiddity](https://www.nuget.org/packages/Quiddity) | 0.2.0 | Quiddity contributors | A port of the Inform 7 toolchain to C#, for running it within a program: compil… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
