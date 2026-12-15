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

## Latest list — 2026-12-15 00:20 UTC

New packages created between 2026-12-14 23:21 UTC and 2026-12-15 00:20 UTC.

[Full CSV](data/new-nuget-packages-2026-12-15T00-20-48-602348Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-14 23:27:57 | [Herrick.AI](https://www.nuget.org/packages/Herrick.AI) | 1.0.0 | Andrew Herrick | One client for the AI plans and keys you already have: Claude, ChatGPT and Code… |
| 2026-12-14 23:28:13 | [PaymentProviders.Api.Airwallex](https://www.nuget.org/packages/PaymentProviders.Api.Airwallex) | 1.0.0 | Roman Lytvyn | .NET client for the Airwallex API |
| 2026-12-14 23:31:05 | [White.Functional](https://www.nuget.org/packages/White.Functional) | 1.0.0 | Tamas Feher | Lightweight, ROP-free Result and Error primitives for modern .NET. |
| 2026-12-14 23:47:13 | [ComponStat](https://www.nuget.org/packages/ComponStat) | 1.2.0 | EPCVR | ComponStat is a C# Libary for viewing component status and information, for an… |
| 2026-12-14 23:50:44 | [its99studios.GDC.Mono](https://www.nuget.org/packages/its99studios.GDC.Mono) | 2.0.0 | its99studios | GDC dialogue language compiler and runtime for Godot .NET projects. |
| 2026-12-14 23:53:57 | [OpenPhysical.TinyCryptoNet](https://www.nuget.org/packages/OpenPhysical.TinyCryptoNet) | 3.0.0 | Mistial Dev | Tiny-Crypto for .NET 8 with span-based AES and SHA-2, X.509 and CMS validation,… |
| 2026-12-14 23:55:13 | [UniversalOffice.Fonts](https://www.nuget.org/packages/UniversalOffice.Fonts) | 0.11.0 | Eric Kono | Open fonts for the UniversalOffice .NET converters (optional): the Noto familie… |
| 2026-12-14 23:58:43 | [MESCIUS.ActiveReports.AI.Web.ja](https://www.nuget.org/packages/MESCIUS.ActiveReports.AI.Web.ja) | 20.2.0 | MESCIUS inc. | ActiveReports AI Web は、WebデザイナにAI帳票機能を統合するASP.NET Coreミドルウェアを提供します。AIアシスタンスライブラ… |
| 2026-12-15 00:02:26 | [Arc56.Generated.n-a-n-d-a-n.ScholarStream](https://www.nuget.org/packages/Arc56.Generated.n-a-n-d-a-n.ScholarStream) | 1.0.1.2026121423 | n-a-n-d-a-n | Generated ARC-56 Algorand smart-contract clients for n-a-n-d-a-n/ScholarStream. |
| 2026-12-15 00:04:44 | [MESCIUS.ActiveReports.Design.AI.Reporting.ja](https://www.nuget.org/packages/MESCIUS.ActiveReports.Design.AI.Reporting.ja) | 20.2.3 | MESCIUS inc. | ActiveReportsは、.NET または .NET Frameworkアプリで帳票を作成するライブラリです。 |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
