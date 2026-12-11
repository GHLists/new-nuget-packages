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

## Latest list — 2026-12-11 07:18 UTC

New packages created between 2026-12-11 06:20 UTC and 2026-12-11 07:18 UTC.

[Full CSV](data/new-nuget-packages-2026-12-11T07-18-41-544216Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-11 06:31:18 | [Senparc.Weixin.MCP.Server](https://www.nuget.org/packages/Senparc.Weixin.MCP.Server) | 0.1.0-beta | Senparc.Weixin.MCP.Server | An MCP server for WeChat SDK. |
| 2026-12-11 06:33:12 | [OpenRTM.Aist](https://www.nuget.org/packages/OpenRTM.Aist) | 0.1.0 | rustorb contributors | OpenRTM-aist for .NET: RT components in C# on OpenRTM-aist (C++) through librtm… |
| 2026-12-11 06:51:40 | [ChikWalletSdk](https://www.nuget.org/packages/ChikWalletSdk) | 0.39.0 | Brandon Haggstrom | An unofficial SDK for building Chik wallets. |
| 2026-12-11 07:00:59 | [Devinno.WinForms](https://www.nuget.org/packages/Devinno.WinForms) | 0.1.0 | Devinno | SkiaSharp 로 그리는 WinForms 컨트롤 라이브러리(.NET 10). 산업용 HMI·일반 앱 화면용 버튼·입력·그래프·게이지·데이터… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
