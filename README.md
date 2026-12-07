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

## Latest list — 2026-12-07 13:21 UTC

New packages created between 2026-12-07 12:18 UTC and 2026-12-07 13:21 UTC.

[Full CSV](data/new-nuget-packages-2026-12-07T13-21-56-203414Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-07 12:28:52 | [iMDsoft.API.SDK](https://www.nuget.org/packages/iMDsoft.API.SDK) | 1.0.1 | iMDsoft | .NET client SDK for the iMDsoft MetaVision Customization and Clinical APIs. Pro… |
| 2026-12-07 12:34:17 | [DnLocator](https://www.nuget.org/packages/DnLocator) | 1.0.0 | Soheil Jashnsaz | A specification-based API for locating and editing .NET assembly metadata and C… |
| 2026-12-07 12:34:39 | [JGUZDV.WebDAVServer](https://www.nuget.org/packages/JGUZDV.WebDAVServer) | 1.0.0-beta1 | Copilot, Thomas Ottenhus | This is a WebDAV server library for ASP.NET Core. It's mostly generated with th… |
| 2026-12-07 12:39:16 | [MarkdownViewer.Win](https://www.nuget.org/packages/MarkdownViewer.Win) | 1.0.0 | GreatBear | WinForms Markdown 查看器控件：拖入窗体、设置 MarkdownFilePath 属性即可显示 .md 文件。内置系统 WebBrowser(… |
| 2026-12-07 12:47:17 | [Duende.Storage.Oracle](https://www.nuget.org/packages/Duende.Storage.Oracle) | 2.0.0 | Duende Software | Package Description |
| 2026-12-07 12:51:54 | [CCF.Clean.EventHub.Kafka](https://www.nuget.org/packages/CCF.Clean.EventHub.Kafka) | 1.0.1 | Jitesh Sonkusare | Kafka producer/consumer library for .NET with OAuth 2.0 (Azure Key Vault signed… |
| 2026-12-07 13:07:24 | [Irnoti.Sdk](https://www.nuget.org/packages/Irnoti.Sdk) | 1.0.0 | irnoti | Official .NET SDK for the irnoti platform API (all services): SMS, OTP, email,… |
| 2026-12-07 13:07:56 | [Irnoti.Sms](https://www.nuget.org/packages/Irnoti.Sms) | 1.0.0 | irnoti | Official .NET SDK for the irnoti platform API (SMS panel services): SMS, OTP, e… |
| 2026-12-07 13:16:28 | [PowerTraces.Abp](https://www.nuget.org/packages/PowerTraces.Abp) | 3.7.5 | PowerTraces contributors | Service tracing for ABP Framework apps: AddServiceTracing<T>() and AddAssemblyT… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
