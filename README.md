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

## Latest list — 2026-12-28 09:19 UTC

New packages created between 2026-12-28 08:20 UTC and 2026-12-28 09:19 UTC.

[Full CSV](data/new-nuget-packages-2026-12-28T09-19-38-394374Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-28 08:23:23 | [Video2Gif](https://www.nuget.org/packages/Video2Gif) | 1.0.0 | Video2Gif contributors | A small .NET wrapper around FFmpeg for converting video files to optimized anim… |
| 2026-12-28 08:25:22 | [Umbraco.Community.DocumentHub](https://www.nuget.org/packages/Umbraco.Community.DocumentHub) | 17.0.0-beta1 | Erik-Jan Westendorp | An extensible, read-only document hub for the Umbraco backoffice: release notes… |
| 2026-12-28 08:25:22 | [Umbraco.Community.DocumentHub.Assets](https://www.nuget.org/packages/Umbraco.Community.DocumentHub.Assets) | 17.0.0-beta1 | Erik-Jan Westendorp | Static backoffice assets for Umbraco.Community.DocumentHub. Install Umbraco.Com… |
| 2026-12-28 08:33:21 | [DotNetDocs.Tests.Shared](https://www.nuget.org/packages/DotNetDocs.Tests.Shared) | 2.0.2 | CloudNimble | Package Description |
| 2026-12-28 08:42:38 | [VeloxDev.Core.WebAssembly](https://www.nuget.org/packages/VeloxDev.Core.WebAssembly) | 17.0.0 | Axvser | VeloxDev.Core browser and WebAssembly substrate: TypeScript object model, compo… |
| 2026-12-28 08:47:18 | [Santosh.App.Core](https://www.nuget.org/packages/Santosh.App.Core) | 1.0.0 | Santosh Kumar | A core library for .NET applications |
| 2026-12-28 08:50:08 | [sealforge](https://www.nuget.org/packages/sealforge) | 1.1.0 | SealForge contributors | SealForge command line signing client. |
| 2026-12-28 08:52:57 | [ManagedCode.Vizerunok](https://www.nuget.org/packages/ManagedCode.Vizerunok) | 0.2.0 | ManagedCode | Give any name its own Ukrainian folk pattern. The same name always gets the sam… |
| 2026-12-28 08:52:58 | [Vizerunok](https://www.nuget.org/packages/Vizerunok) | 0.1.0 | ManagedCode | Draw Ukrainian folk patterns and badges from names, with a story for every SVG. |
| 2026-12-28 08:55:06 | [Apache.Luovell.Word](https://www.nuget.org/packages/Apache.Luovell.Word) | 0.1.2-incubating | The Apache Software Foundation | Apache Luovell (incubating) Word module: fills docx templates without COM or in… |
| 2026-12-28 09:00:46 | [Hsic.Configuration.Decryption](https://www.nuget.org/packages/Hsic.Configuration.Decryption) | 1.0.0 | 周景盛 | 在 .NET 配置体系中自动识别并解密以密文形式存储的配置值，支持 **SM4-CBC** 与 **SM4-GCM**，兼容 Nacos 等远程配置源的热更新。 |
| 2026-12-28 09:07:20 | [DotKtX.Compose.UI.Annotations](https://www.nuget.org/packages/DotKtX.Compose.UI.Annotations) | 0.4.6 | yutaka | Annotations that Compose UI backends on DotKt put on their API to declare requi… |
| 2026-12-28 09:07:22 | [DotKtX.Compose.UI.WinUI](https://www.nuget.org/packages/DotKtX.Compose.UI.WinUI) | 0.4.6 | yutaka | WinUI 3 for the Compose runtime on DotKt: application and windows, controls, la… |
| 2026-12-28 09:07:23 | [DotKtX.Compose.UI.AppKit](https://www.nuget.org/packages/DotKtX.Compose.UI.AppKit) | 0.4.6 | yutaka | AppKit (macOS) for the Compose runtime on DotKt: application and windows, contr… |
| 2026-12-28 09:09:53 | [ExpressiveParser.Generators](https://www.nuget.org/packages/ExpressiveParser.Generators) | 4.0.0-preview1 | Shaun Lawrence | Optional compile-time model binding for ExpressiveParser. |
| 2026-12-28 09:09:55 | [ExpressiveParser.DependencyInjection](https://www.nuget.org/packages/ExpressiveParser.DependencyInjection) | 4.0.0-preview1 | Shaun Lawrence | Optional scoped registration of Expressive contexts, typed functions and operat… |
| 2026-12-28 09:12:25 | [Paper.RevitDocs.Mcp](https://www.nuget.org/packages/Paper.RevitDocs.Mcp) | 1.0.1 | Cazorlas | Local, read-only STDIO MCP server for versioned Revit API documentation, review… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
