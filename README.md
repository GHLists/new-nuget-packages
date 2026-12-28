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

## Latest list — 2026-12-28 08:20 UTC

New packages created between 2026-12-28 07:18 UTC and 2026-12-28 08:20 UTC.

[Full CSV](data/new-nuget-packages-2026-12-28T08-20-21-41176Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-28 07:26:37 | [Basix.String](https://www.nuget.org/packages/Basix.String) | 0.1.0-beta | kkatou7209 | Package Description |
| 2026-12-28 07:28:29 | [WASU.Plugin.StandaloneApp](https://www.nuget.org/packages/WASU.Plugin.StandaloneApp) | 26.1228.15 | WASU.Plugin.StandaloneApp | Package Description |
| 2026-12-28 07:31:59 | [AppOS.Xunit](https://www.nuget.org/packages/AppOS.Xunit) | 10.1.0 | AppOS.Xunit | Package Description |
| 2026-12-28 07:32:01 | [AppOS.Xunit.API](https://www.nuget.org/packages/AppOS.Xunit.API) | 10.1.0 | AppOS.Xunit.API | Package Description |
| 2026-12-28 07:39:12 | [CodeBrix.WebcamV2.MitLicenseForever](https://www.nuget.org/packages/CodeBrix.WebcamV2.MitLicenseForever) | 1.0.362.458 | Jeremy Ellis | A webcam library for .NET on Windows, macOS and Linux: finds the connected came… |
| 2026-12-28 07:39:30 | [CodeBrix.WebcamV2.Android.MitLicenseForever](https://www.nuget.org/packages/CodeBrix.WebcamV2.Android.MitLicenseForever) | 1.0.362.458 | Jeremy Ellis | The Android camera backend for CodeBrix.WebcamV2: one registration call, and th… |
| 2026-12-28 07:39:55 | [CodeBrix.WebcamV2.Audio.MitLicenseForever](https://www.nuget.org/packages/CodeBrix.WebcamV2.Audio.MitLicenseForever) | 1.0.362.458 | Jeremy Ellis | Records from the microphone that belongs to a webcam, for CodeBrix.WebcamV2: fi… |
| 2026-12-28 07:40:39 | [DotKtX.Experimental.LspSupport](https://www.nuget.org/packages/DotKtX.Experimental.LspSupport) | 0.9.27 | DotKtX | Experimental JetBrains Kotlin LSP workspace generation for DotKt projects. Regi… |
| 2026-12-28 07:51:45 | [CodeBrix.VideoPlayback.Streaming.MitLicenseForever](https://www.nuget.org/packages/CodeBrix.VideoPlayback.Streaming.MitLicenseForever) | 1.0.362.471 | Jeremy Ellis | A player client for live video streams: receives live WebM over HTTP and HTTPS… |
| 2026-12-28 07:53:17 | [Int2Dds](https://www.nuget.org/packages/Int2Dds) | 1.0.1 | IntellectusCorp | C# binding for int2DDS - a high-performance DDS implementation |
| 2026-12-28 08:00:36 | [CodeBrix.VideoEncoding.StreamServer.MitLicenseForever](https://www.nuget.org/packages/CodeBrix.VideoEncoding.StreamServer.MitLicenseForever) | 1.0.362.480 | Jeremy Ellis | A live video stream server for .NET applications: takes one stream in and passe… |
| 2026-12-28 08:08:11 | [Basix](https://www.nuget.org/packages/Basix) | 0.1.0-beta | kkatou7209 | Installs all the Basix packages, small extension methods for the basic types of… |
| 2026-12-28 08:14:21 | [Hits.ExportEngine](https://www.nuget.org/packages/Hits.ExportEngine) | 3.0.0 | Hits.ExportEngine contributors | Export CSV and database records to XLSX, CSV, JSON and tab-delimited text with… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
