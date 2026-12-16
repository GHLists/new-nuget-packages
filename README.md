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

## Latest list — 2026-12-16 12:20 UTC

New packages created between 2026-12-16 11:20 UTC and 2026-12-16 12:20 UTC.

[Full CSV](data/new-nuget-packages-2026-12-16T12-20-29-069755Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-16 11:25:18 | [VSharp.Cli](https://www.nuget.org/packages/VSharp.Cli) | 1.0.0 | vsharp | V# 命令行：文件执行 + REPL。 |
| 2026-12-16 11:25:45 | [VSharp.Core](https://www.nuget.org/packages/VSharp.Core) | 1.0.0 | VSharp.Core | V# 语言核心：词法分析、语法分析、AST。 |
| 2026-12-16 11:26:06 | [VSharp.Runtime](https://www.nuget.org/packages/VSharp.Runtime) | 1.0.0 | VSharp.Runtime | V# 运行时：解释器、作用域、内置函数、引擎门面。 |
| 2026-12-16 11:34:50 | [Duxel.LiquidGlass](https://www.nuget.org/packages/Duxel.LiquidGlass) | 0.5.9 | dimohy | Optional Liquid Glass controls, optical effects and interaction for Duxel. Use… |
| 2026-12-16 11:41:59 | [Eikon.Preview](https://www.nuget.org/packages/Eikon.Preview) | 0.0.2 | Eel2000 | The [Preview] attribute for Eikon, the live canvas previewer for .NET MAUI (lik… |
| 2026-12-16 12:01:58 | [ComPDF_Generation.NetCore](https://www.nuget.org/packages/ComPDF_Generation.NetCore) | 2.0.0 | PDF Technologies, Inc. | Generate PDFs on Windows x64 and Linux x64 from HTML, JSON templates, EML and M… |
| 2026-12-16 12:08:35 | [VatSysExtensions.Core](https://www.nuget.org/packages/VatSysExtensions.Core) | 0.4.0 | Eoin Motherway | A basic set of helpers and abstractions for vatSys plugins. |
| 2026-12-16 12:08:35 | [VatSysExtensions.Fallout](https://www.nuget.org/packages/VatSysExtensions.Fallout) | 0.4.0 | Eoin Motherway | Fallout build tasks that package and install vatSys extensions. |
| 2026-12-16 12:08:37 | [VatSysExtensions.Hosting](https://www.nuget.org/packages/VatSysExtensions.Hosting) | 0.4.0 | Eoin Motherway | Hosting framework for creating vatSys extensions. |
| 2026-12-16 12:08:38 | [VatSysExtensions.Messaging](https://www.nuget.org/packages/VatSysExtensions.Messaging) | 0.4.0 | Eoin Motherway | Inter-plugin messaging for vatSys plugins. |
| 2026-12-16 12:08:39 | [VatSysExtensions.Messaging.MediatR](https://www.nuget.org/packages/VatSysExtensions.Messaging.MediatR) | 0.4.0 | Eoin Motherway | Handles the messages of the vatSys Extensions messenger with MediatR. |
| 2026-12-16 12:08:40 | [VatSysExtensions.Wpf](https://www.nuget.org/packages/VatSysExtensions.Wpf) | 0.4.0 | Eoin Motherway | Support for WPF views in vatSys windows. |
| 2026-12-16 12:08:57 | [ComPDF_Generation.NetFramework](https://www.nuget.org/packages/ComPDF_Generation.NetFramework) | 2.0.0 | PDF Technologies, Inc. | Generate PDFs from HTML, JSON templates, EML and MSG email, or C# layout elemen… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
