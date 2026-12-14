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

## Latest list — 2026-12-14 02:19 UTC

New packages created between 2026-12-14 01:22 UTC and 2026-12-14 02:19 UTC.

[Full CSV](data/new-nuget-packages-2026-12-14T02-19-04-823969Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-14 01:48:33 | [QClr.Qnx](https://www.nuget.org/packages/QClr.Qnx) | 0.2.1-preview | Allister Beharry | QNX for C# on QCLR's Mono runtime: message passing (channels, connections, mess… |
| 2026-12-14 01:49:31 | [ManagedWasapi](https://www.nuget.org/packages/ManagedWasapi) | 1.0.0 | Tiglate Pileser III | Stereo PCM rendering and playback controls for Windows WASAPI shared mode. |
| 2026-12-14 01:49:43 | [CsvKit](https://www.nuget.org/packages/CsvKit) | 1.0.0 | Tateeda | A SIMD accelerated, allocation free CSV reader and RFC 4180 writer for .NET. |
| 2026-12-14 01:49:47 | [CsvKit.Linq](https://www.nuget.org/packages/CsvKit.Linq) | 1.0.0 | Tateeda | A LINQ provider for CsvKit: queries that read only the columns and rows they us… |
| 2026-12-14 02:00:04 | [AITooling](https://www.nuget.org/packages/AITooling) | 0.1.0 | AITooling | Lets AI models call your ASP.NET Core actions and tool classes: publishes their… |
| 2026-12-14 02:04:47 | [QClr.Usb](https://www.nuget.org/packages/QClr.Usb) | 0.2.1-preview | Allister Beharry | USB devices from C# Tier 0 programs (netrt1.0) on QNX 8, through QNX's libusbdi… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
