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

## Latest list — 2026-12-13 06:20 UTC

New packages created between 2026-12-13 05:19 UTC and 2026-12-13 06:20 UTC.

[Full CSV](data/new-nuget-packages-2026-12-13T06-20-33-040603Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-13 05:21:27 | [McModInfo.Parser](https://www.nuget.org/packages/McModInfo.Parser) | 1.0.0 | LuLu-ling | Fast, allocation-conscious, non-locking parser for Minecraft mod files: mod inf… |
| 2026-12-13 05:25:49 | [SharpAstro.QHYCCD.SDK](https://www.nuget.org/packages/SharpAstro.QHYCCD.SDK) | 3.0.451 | QHYCCD.SDK | Implements accessing the QHYCCD cameras using .NET |
| 2026-12-13 05:25:55 | [SharpAstro.ZWOptical.SDK](https://www.nuget.org/packages/SharpAstro.ZWOptical.SDK) | 7.0.1071 | ZWOptical.SDK | Implements accessing the ZWO ASI, EAF and EFW devices using .NET |
| 2026-12-13 05:26:00 | [OpenCvSharp5.TensorExtensions](https://www.nuget.org/packages/OpenCvSharp5.TensorExtensions) | 5.1.0.20261213 | shimat | Borrow OpenCvSharp Mat data as a strided TensorSpan. |
| 2026-12-13 05:26:30 | [SharpAstro.ToupTek.SDK](https://www.nuget.org/packages/SharpAstro.ToupTek.SDK) | 2.0.361 | ToupTek.SDK | Implements accessing ToupTek cameras, and the rebadged families on the same SDK… |
| 2026-12-13 05:29:56 | [MetaFrm.Razor.Login.net11.0](https://www.nuget.org/packages/MetaFrm.Razor.Login.net11.0) | 11.0.1 | dsun | Meta Framework (Multi platform & Meta management) |
| 2026-12-13 05:36:07 | [MetaFrm.Razor.Logout.net11.0](https://www.nuget.org/packages/MetaFrm.Razor.Logout.net11.0) | 11.0.1 | dsun | Meta Framework (Multi platform & Meta management) |
| 2026-12-13 05:38:22 | [AwAUI.Cli](https://www.nuget.org/packages/AwAUI.Cli) | 0.2.9 | AwAUI | AwAUI development tools for project scaffolding, diagnostics and live UI debugg… |
| 2026-12-13 05:39:11 | [SharpAstro.PlayerOne.SDK](https://www.nuget.org/packages/SharpAstro.PlayerOne.SDK) | 3.15.281 | PlayerOne.SDK | Implements accessing Player One cameras and filter wheels using .NET |
| 2026-12-13 05:39:33 | [SharpAstro.SVBony.SDK](https://www.nuget.org/packages/SharpAstro.SVBony.SDK) | 1.17.161 | SVBony.SDK | Implements accessing SVBONY cameras (the SVBCameraSDK line: SV305, SV405CC, SV5… |
| 2026-12-13 05:44:49 | [MetaFrm.Razor.NavMenu.net11.0](https://www.nuget.org/packages/MetaFrm.Razor.NavMenu.net11.0) | 11.0.1 | dsun | Meta Framework (Multi platform & Meta management) |
| 2026-12-13 05:57:11 | [IndieBoost.Maui](https://www.nuget.org/packages/IndieBoost.Maui) | 0.1.0 | TforT | TforT Indie Boost promotion banner SDK for .NET MAUI Android applications. |
| 2026-12-13 06:03:53 | [WebNet.OrleansToolkit.MartenGrainDirectory](https://www.nuget.org/packages/WebNet.OrleansToolkit.MartenGrainDirectory) | 1.0.0 | makutamiserix,miserix13 | The Marten grain directory provider for .NET Orleans |
| 2026-12-13 06:05:41 | [MetaFrm.Razor.PasswordReset.net11.0](https://www.nuget.org/packages/MetaFrm.Razor.PasswordReset.net11.0) | 11.0.1 | dsun | Meta Framework (Multi platform & Meta management) |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
