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

## Latest list — 2026-12-02 18:22 UTC

New packages created between 2026-12-02 17:21 UTC and 2026-12-02 18:22 UTC.

[Full CSV](data/new-nuget-packages-2026-12-02T18-22-46-337028Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-02 17:27:03 | [UILayout.Windowing](https://www.nuget.org/packages/UILayout.Windowing) | 0.1.0 | Mike Oliphant | Native windows for .NET apps on Windows and Linux (X11): top-level and child wi… |
| 2026-12-02 17:27:18 | [UILayout.Skia](https://www.nuget.org/packages/UILayout.Skia) | 0.1.0 | Mike Oliphant | UILayout on SkiaSharp: a layout-based, cross-platform UI library for .NET, draw… |
| 2026-12-02 17:28:08 | [UILayout.ImageSheetProcessor](https://www.nuget.org/packages/UILayout.ImageSheetProcessor) | 0.1.0 | Mike Oliphant | Build-time image sheets for UILayout apps: renders an app's SVGs, PNGs and font… |
| 2026-12-02 17:28:24 | [UILayout.MonoGame](https://www.nuget.org/packages/UILayout.MonoGame) | 0.1.0 | Mike Oliphant | UILayout on MonoGame: a layout-based, cross-platform UI library for .NET, drawn… |
| 2026-12-02 17:32:32 | [EcoSQL.Request.Item.NET10](https://www.nuget.org/packages/EcoSQL.Request.Item.NET10) | 2.0.0 | Sleddie | Package Description |
| 2026-12-02 17:36:43 | [Conch](https://www.nuget.org/packages/Conch) | 0.5.1 | Tom Laird-McConnell | A TUI application shell: a windowing environment for terminal apps. Hosts multi… |
| 2026-12-02 17:42:48 | [Faultline.AspNetCore](https://www.nuget.org/packages/Faultline.AspNetCore) | 0.2.0 | Brad Westness | ASP.NET Core / Kestrel virtual transport (IConnectionListenerFactory) for Fault… |
| 2026-12-02 17:42:50 | [Faultline.Tool](https://www.nuget.org/packages/Faultline.Tool) | 0.2.0 | Brad Westness | CLI tool for Faultline deterministic simulation testing — audit C# codebases fo… |
| 2026-12-02 17:51:21 | [TylerWarner.Inventor.Api.iLogic.Automation](https://www.nuget.org/packages/TylerWarner.Inventor.Api.iLogic.Automation) | 2027.2.0 | TylerWarner | Unofficial package. Autodesk Inventor iLogic automation reference assembly. For… |
| 2026-12-02 17:51:30 | [TylerWarner.Inventor.Api.iLogic.Interfaces](https://www.nuget.org/packages/TylerWarner.Inventor.Api.iLogic.Interfaces) | 2027.2.0 | TylerWarner | Unofficial package. Autodesk Inventor iLogic interfaces reference assembly. For… |
| 2026-12-02 17:51:38 | [TylerWarner.Inventor.Api.iLogic.Runtime](https://www.nuget.org/packages/TylerWarner.Inventor.Api.iLogic.Runtime) | 2027.2.0 | TylerWarner | Unofficial package. Autodesk Inventor iLogic rule runtime reference assembly. F… |
| 2026-12-02 17:51:44 | [Userlink.Umbraco](https://www.nuget.org/packages/Userlink.Umbraco) | 0.4.3 | Userlink | Puts the Userlink chat (and search and voice) on every page of an Umbraco site,… |
| 2026-12-02 17:51:46 | [TylerWarner.Inventor.Api.iLogic.Types](https://www.nuget.org/packages/TylerWarner.Inventor.Api.iLogic.Types) | 2027.2.0 | TylerWarner | Unofficial package. Autodesk Inventor iLogic types reference assembly. For Inve… |
| 2026-12-02 17:51:54 | [TylerWarner.Inventor.Api.Interop](https://www.nuget.org/packages/TylerWarner.Inventor.Api.Interop) | 2027.2.0 | TylerWarner | Unofficial package. Autodesk Inventor API interop reference assembly. For Inven… |
| 2026-12-02 17:56:03 | [EcoSQL.Request.Item](https://www.nuget.org/packages/EcoSQL.Request.Item) | 2.0.0 | Sleddie | Package Description |
| 2026-12-02 18:07:32 | [CompuMaster.Excel.ClosedXml](https://www.nuget.org/packages/CompuMaster.Excel.ClosedXml) | 2026.12.2 | CompuMaster GmbH | ClosedXML adapter for the CompuMaster ExcelOps API, including worksheet editing… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
