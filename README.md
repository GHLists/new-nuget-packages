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

## Latest list — 2026-12-30 03:20 UTC

New packages created between 2026-12-30 02:23 UTC and 2026-12-30 03:20 UTC.

[Full CSV](data/new-nuget-packages-2026-12-30T03-20-49-357415Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-30 02:24:05 | [OpenAxis](https://www.nuget.org/packages/OpenAxis) | 1.1.0 | Icebound Flame LLC | C# client SDK for the OpenAxis input protocol, with geometry and diagnostics he… |
| 2026-12-30 02:24:55 | [Muonroi.Pdf.Fonts.NotoColorEmoji](https://www.nuget.org/packages/Muonroi.Pdf.Fonts.NotoColorEmoji) | 1.0.0 | Le Anh Phi | Optional Noto Color Emoji CBDT embedded font pack (SIL OFL-1.1, ~11 MB) and IFo… |
| 2026-12-30 02:24:57 | [Muonroi.Pdf.Fonts.NotoSansJP](https://www.nuget.org/packages/Muonroi.Pdf.Fonts.NotoSansJP) | 1.0.0 | Le Anh Phi | Optional Noto Sans JP Regular/Bold embedded font pack (SIL OFL-1.1, ~11 MB) and… |
| 2026-12-30 02:24:58 | [Muonroi.Pdf.Fonts.NotoSansKR](https://www.nuget.org/packages/Muonroi.Pdf.Fonts.NotoSansKR) | 1.0.0 | Le Anh Phi | Optional Noto Sans KR Regular/Bold embedded font pack (SIL OFL-1.1, ~12 MB) and… |
| 2026-12-30 02:28:15 | [ZL.Iot.Runner.Engine](https://www.nuget.org/packages/ZL.Iot.Runner.Engine) | 1.0.0 | dingyuw | Runner 采集引擎公共库：命令行解析、路径策略、单实例检测、服务宿主、健康检查、日志、标签校验等跨宿主共享能力 |
| 2026-12-30 02:40:38 | [AlibabaCloud.SDK.Promotion20161220](https://www.nuget.org/packages/AlibabaCloud.SDK.Promotion20161220) | 1.0.0 | Alibaba Cloud | Alibaba Cloud Promotion (20161220) SDK Library for .NET |
| 2026-12-30 02:41:55 | [ZaminSDK](https://www.nuget.org/packages/ZaminSDK) | 1.1.0 | ZaminSDK | ZaminSDK for Authentication, Database, Zamin ID and notification inboxes. |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
