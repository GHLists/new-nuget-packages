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

## Latest list — 2026-12-26 10:21 UTC

New packages created between 2026-12-26 09:19 UTC and 2026-12-26 10:21 UTC.

[Full CSV](data/new-nuget-packages-2026-12-26T10-21-22-698999Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-26 09:26:35 | [Supprocom.CSharp2CUDA.Emulation](https://www.nuget.org/packages/Supprocom.CSharp2CUDA.Emulation) | 0.1.0 | Supprocom | Commercial or AGPL-3.0. CUDA's device functions, types and threads in C#: write… |
| 2026-12-26 09:27:20 | [Egulu.Sdk](https://www.nuget.org/packages/Egulu.Sdk) | 0.1.0 | Egulu.Sdk | Egulu Cloud .NET SDK generated from OpenAPI 3.1 (ADR-0705). |
| 2026-12-26 09:28:46 | [egulu](https://www.nuget.org/packages/egulu) | 0.1.324-alpha | Egulu | Egulu Cloud command-line interface generated from OpenAPI 3.1 (ADR-0705). |
| 2026-12-26 09:29:57 | [Egulu.Hosting](https://www.nuget.org/packages/Egulu.Hosting) | 0.1.324-alpha | Egulu | Deploys a .NET Aspire app to Egulu with aspire deploy. |
| 2026-12-26 09:30:33 | [Egulu.Templates](https://www.nuget.org/packages/Egulu.Templates) | 0.1.324-alpha | Egulu | dotnet new templates for Egulu: egulu-aspire, a .NET Aspire app ready for aspir… |
| 2026-12-26 09:31:54 | [QiPaymentSdk](https://www.nuget.org/packages/QiPaymentSdk) | 1.0.0 | Abbas Al-Mussawi | C# SDK for the QiCard Payment Gateway (developers-gate.qi.iq). Create, query, r… |
| 2026-12-26 09:32:51 | [KayCue](https://www.nuget.org/packages/KayCue) | 0.1.0 | The KayCue authors | Lets an application's users query its database in Kusto Query Language (KQL) |
| 2026-12-26 09:39:52 | [Gwj.Merchant.Meslib](https://www.nuget.org/packages/Gwj.Merchant.Meslib) | 1.0.0.2 | GWJTECH | MES 商户公共库与商户实现整体包，用于旧版自动线程序 |
| 2026-12-26 09:41:18 | [XTools.Contracts](https://www.nuget.org/packages/XTools.Contracts) | 1.0.0 | yiszza | Interfaces and data types for building XTools launcher plugins with .NET. |
| 2026-12-26 09:47:15 | [Line.Framework.DepthScope](https://www.nuget.org/packages/Line.Framework.DepthScope) | 2026.1226.0 | SmellyFish | 3D scope layer for Line.Framework (Scope / ScopeObject / ScopeView) |
| 2026-12-26 09:47:16 | [Line.Framework.DepthScope.Default](https://www.nuget.org/packages/Line.Framework.DepthScope.Default) | 2026.1226.0 | SmellyFish | Default implementations for Line.Framework.DepthScope (ScopeView, ScreenScopeOb… |
| 2026-12-26 09:50:09 | [AllAboard](https://www.nuget.org/packages/AllAboard) | 0.1.0 | davidsho | A process waits for a known list of participants to finish work on one entity,… |
| 2026-12-26 09:56:15 | [DrawnUi.Add3d.Ktx2](https://www.nuget.org/packages/DrawnUi.Add3d.Ktx2) | 11.0.1-pre10 | Nick Kovalsky aka AppoMobi an… | Add this package to open glTF models with KTX2 / Basis Universal pictures (KHR_… |
| 2026-12-26 10:00:40 | [MDISVG](https://www.nuget.org/packages/MDISVG) | 1.0.0 | norawl2190 | Material Design Icons for WPF and WinForms. |
| 2026-12-26 10:01:21 | [MDISVG.WinForms](https://www.nuget.org/packages/MDISVG.WinForms) | 1.0.0 | norawl2190 | Material Design Icons for WPF and WinForms. |
| 2026-12-26 10:01:44 | [MDISVG.Wpf](https://www.nuget.org/packages/MDISVG.Wpf) | 1.0.0 | norawl2190 | Material Design Icons for WPF and WinForms. |
| 2026-12-26 10:12:20 | [Chuongmep.Acad.Api.AcWindows](https://www.nuget.org/packages/Chuongmep.Acad.Api.AcWindows) | 2027.0.0 | chuongmep | AcWindows.dll reference assembly for AutoCAD 2027 .NET plugin development. Unof… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
