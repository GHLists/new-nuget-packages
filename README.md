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

## Latest list — 2026-12-28 07:18 UTC

New packages created between 2026-12-28 06:19 UTC and 2026-12-28 07:18 UTC.

[Full CSV](data/new-nuget-packages-2026-12-28T07-18-59-780687Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-28 06:36:54 | [KhoKey.Sdk](https://www.nuget.org/packages/KhoKey.Sdk) | 0.1.1 | KHO KEY | KHO KEY runtime licensing client for .NET 8 |
| 2026-12-28 06:43:56 | [UE.Toolkit.SenbeiTypes](https://www.nuget.org/packages/UE.Toolkit.SenbeiTypes) | 1.0.3 | Rirurin | UE Toolkit generated classes and structs for Rune Factory: Guardians of Azuma (… |
| 2026-12-28 06:45:56 | [Tinver.Sms](https://www.nuget.org/packages/Tinver.Sms) | 1.0.0 | Tinver | 틴버 문자 API (Korean SMS/LMS/MMS) client — send, reserve, results, idempotent retr… |
| 2026-12-28 07:04:07 | [CodeBrix.VideoEncoding.Streaming.MitLicenseForever](https://www.nuget.org/packages/CodeBrix.VideoEncoding.Streaming.MitLicenseForever) | 1.0.362.423 | Jeremy Ellis | Live video streaming for .NET: draws overlays (logos, banners, animated caption… |
| 2026-12-28 07:04:29 | [CodeBrix.VideoEncoding.Streaming.Core.MitLicenseForever](https://www.nuget.org/packages/CodeBrix.VideoEncoding.Streaming.Core.MitLicenseForever) | 1.0.362.423 | Jeremy Ellis | The live streaming protocols for .NET: serves video and sound that are already… |
| 2026-12-28 07:04:50 | [WinFrame](https://www.nuget.org/packages/WinFrame) | 0.1.0 | YeahOSS | Windows 窗口 chrome 库：无边框、自定义标题栏、背景材质、全屏 |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
