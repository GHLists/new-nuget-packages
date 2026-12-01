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

## Latest list — 2026-12-01 05:21 UTC

New packages created between 2026-12-01 04:19 UTC and 2026-12-01 05:21 UTC.

[Full CSV](data/new-nuget-packages-2026-12-01T05-21-58-324638Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-01 04:20:04 | [ReSight](https://www.nuget.org/packages/ReSight) | 0.1.0 | Joever E. Monceda | Self-hosted ASP.NET Core request tracing, SQL Server storage, an embedded appli… |
| 2026-12-01 04:21:08 | [Findx.Extensions.WorkflowCore.AspNetCore](https://www.nuget.org/packages/Findx.Extensions.WorkflowCore.AspNetCore) | 11.1.2026.1202 | Findx.Extensions.WorkflowCore… | Findx工作流 Web API 扩展模块（依赖 ASP.NET Core） |
| 2026-12-01 04:30:19 | [Superroute.SNav](https://www.nuget.org/packages/Superroute.SNav) | 0.2.0 | Goodneo Solutions | sNav for .NET: in-app turn-by-turn navigation for a whole delivery run. The nav… |
| 2026-12-01 04:30:21 | [Superroute.SNav.WinForms](https://www.nuget.org/packages/Superroute.SNav.WinForms) | 0.2.0 | Goodneo Solutions | sNav for Windows Forms: the guidance view of in-app turn-by-turn navigation for… |
| 2026-12-01 04:30:26 | [Superroute.SNav.Wpf](https://www.nuget.org/packages/Superroute.SNav.Wpf) | 0.2.0 | Goodneo Solutions | sNav for WPF: the guidance view of in-app turn-by-turn navigation for a whole d… |
| 2026-12-01 04:34:09 | [CommunityToolkit.Aspire.Hosting.Rust.Extensions](https://www.nuget.org/packages/CommunityToolkit.Aspire.Hosting.Rust.Extensions) | 17.0.0 | Microsoft.Toolkit,dotnetfound… | An Aspire integration for running Rust applications with Bacon. |
| 2026-12-01 04:34:26 | [CommunityToolkit.Aspire.VLLM](https://www.nuget.org/packages/CommunityToolkit.Aspire.VLLM) | 17.0.0 | Microsoft.Toolkit,dotnetfound… | An Aspire client integration that registers a Microsoft.Extensions.AI IChatClie… |
| 2026-12-01 04:38:17 | [RC3PO.Barcode.McpServer](https://www.nuget.org/packages/RC3PO.Barcode.McpServer) | 0.1.0 | Renan Carlos | MCP server (stdio) to generate and validate barcodes with RC3PO.Barcode. |
| 2026-12-01 04:38:17 | [RC3PO.Barcode](https://www.nuget.org/packages/RC3PO.Barcode) | 0.1.0 | Renan Carlos | Zero-dependency 1D and 2D barcode generation (QR Code, Data Matrix, PDF417, Azt… |
| 2026-12-01 04:38:18 | [RC3PO.Barcode.SkiaSharp](https://www.nuget.org/packages/RC3PO.Barcode.SkiaSharp) | 0.1.0 | Renan Carlos | SkiaSharp renderer for RC3PO.Barcode (PNG, JPEG, WebP). |
| 2026-12-01 04:39:12 | [TqkLibrary.Asp.ToolKit.ViewModels.AspNetCore](https://www.nuget.org/packages/TqkLibrary.Asp.ToolKit.ViewModels.AspNetCore) | 1.0.0 | tqk2811 | ASP.NET Core server side of the TqkLibrary.Asp.ToolKit.ViewModels API envelope:… |
| 2026-12-01 04:54:35 | [Shirasagi0012.Material3Expressive.Avalonia.SmoothScroll](https://www.nuget.org/packages/Shirasagi0012.Material3Expressive.Avalonia.SmoothScroll) | 12.0.0.2-m3 | SmoothScroll.Avalonia.Controls | A fork adding features needed for Material3Expressive.Avalonia; Scrolling, pann… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
