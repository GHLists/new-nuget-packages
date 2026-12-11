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

## Latest list — 2026-12-11 09:22 UTC

New packages created between 2026-12-11 08:20 UTC and 2026-12-11 09:22 UTC.

[Full CSV](data/new-nuget-packages-2026-12-11T09-22-05-523319Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-11 08:28:18 | [StencilPrint.Calibration](https://www.nuget.org/packages/StencilPrint.Calibration) | 0.1.0 | js-upup | Calculate a corrected stencil print size from a measured calibration ruler. Sou… |
| 2026-12-11 08:30:54 | [guoCAD.Templates](https://www.nuget.org/packages/guoCAD.Templates) | 1.0.1 | gwhsunny23 | AutoCAD 二次开发（CAD 插件）项目模板，基于 dotnet new 模板引擎。安装后在 Visual Studio 2022 的「创建新项目」和 d… |
| 2026-12-11 08:40:42 | [Arazor](https://www.nuget.org/packages/Arazor) | 0.2.0 | fanglin | Write native desktop UI with Razor syntax and C#: .arazor files become Avalonia… |
| 2026-12-11 08:49:49 | [HKInfoware.Pavan.Api](https://www.nuget.org/packages/HKInfoware.Pavan.Api) | 2.4.1 | HK Infoware Limited | Send push notifications, email, SMS and WhatsApp through Pavan from ASP.NET Web… |
| 2026-12-11 08:50:16 | [HKInfoware.Pavan.iOS](https://www.nuget.org/packages/HKInfoware.Pavan.iOS) | 2.3.3 | HK Infoware Limited | Pavan notifications for .NET for iOS apps (direct APNs). |
| 2026-12-11 08:55:57 | [HotPack.AutoMapper](https://www.nuget.org/packages/HotPack.AutoMapper) | 2026.12.11.5 | HotPack.AutoMapper | Package Description |
| 2026-12-11 08:55:59 | [HotPack.Database](https://www.nuget.org/packages/HotPack.Database) | 2026.12.11.5 | HotPack.Database | Package Description |
| 2026-12-11 09:00:55 | [JYPPX.TensorRT.CSharp.API.Tools](https://www.nuget.org/packages/JYPPX.TensorRT.CSharp.API.Tools) | 4.0.1 | JYPPX | Optional ONNX build/cache tools and full-graph YOLO26 sessions for the TensorRT… |
| 2026-12-11 09:08:41 | [IzumiUI](https://www.nuget.org/packages/IzumiUI) | 1.0.0 | IzumiUI | Modern Avalonia control library. |
| 2026-12-11 09:08:50 | [IzumiUI.Fonts](https://www.nuget.org/packages/IzumiUI.Fonts) | 1.0.0 | IzumiUI.Fonts | Package Description |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
