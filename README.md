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

## Latest list — 2026-12-15 16:21 UTC

New packages created between 2026-12-15 15:22 UTC and 2026-12-15 16:21 UTC.

[Full CSV](data/new-nuget-packages-2026-12-15T16-21-09-720107Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-15 15:29:26 | [InauguralSwim](https://www.nuget.org/packages/InauguralSwim) | 0.1.0-alpha | Ian Johnson | Writes TypeScript, Dart and Java from a documented subset of C#. |
| 2026-12-15 15:29:27 | [InauguralSwim.Annotations](https://www.nuget.org/packages/InauguralSwim.Annotations) | 0.1.0-alpha | Ian Johnson | The attributes of InauguralSwim's escape hatches, Bind, Native, DotNetOnly and… |
| 2026-12-15 15:29:28 | [InauguralSwim.Tool](https://www.nuget.org/packages/InauguralSwim.Tool) | 0.1.0-alpha | Ian Johnson | The command swim, which writes the targets of swim.json from its C# units. |
| 2026-12-15 15:29:29 | [InauguralSwim.Build](https://www.nuget.org/packages/InauguralSwim.Build) | 0.1.0-alpha | Ian Johnson | Runs swim check after compile when the project's folder holds swim.json, and fa… |
| 2026-12-15 15:29:45 | [OSKSoft.OSKHtmlToPdf](https://www.nuget.org/packages/OSKSoft.OSKHtmlToPdf) | 0.9.1 | Samuele Gaggioli | Converts HTML pages to PDF documents and images with headless Chromium: multipl… |
| 2026-12-15 15:30:40 | [OSKSoft.OSKHtmlToPdf.Cli](https://www.nuget.org/packages/OSKSoft.OSKHtmlToPdf.Cli) | 0.9.1 | Samuele Gaggioli | Command line program that converts HTML pages to PDF documents and images with… |
| 2026-12-15 15:31:23 | [ViettelConnect.MySign](https://www.nuget.org/packages/ViettelConnect.MySign) | 1.0.1 | ViettelConnect Contributors | Community .NET SDK for Viettel MySign remote signing. Signs SHA256 hashes only:… |
| 2026-12-15 15:34:16 | [PANiXiDA.Core.ArchitectureTests.DependencyInjection](https://www.nuget.org/packages/PANiXiDA.Core.ArchitectureTests.DependencyInjection) | 1.0.6 | PANiXiDA | Runtime architecture tests for module service registration in .NET applications. |
| 2026-12-15 15:34:18 | [PANiXiDA.Core.ArchitectureTests.TestConventions](https://www.nuget.org/packages/PANiXiDA.Core.ArchitectureTests.TestConventions) | 1.0.6 | PANiXiDA | Reusable architecture tests for source file and test method conventions in .NET… |
| 2026-12-15 15:35:05 | [Flogger.Sdk](https://www.nuget.org/packages/Flogger.Sdk) | 0.1.0 | Flogger | Logs, traces and errors for .NET apps, sent to Flogger. Built on OpenTelemetry. |
| 2026-12-15 15:35:06 | [Flogger.Sdk.AspNetCore](https://www.nuget.org/packages/Flogger.Sdk.AspNetCore) | 0.1.0 | Flogger | ASP.NET Core integration for Flogger: request tracing, error capture with reque… |
| 2026-12-15 15:35:06 | [Flogger.Sdk.Serilog](https://www.nuget.org/packages/Flogger.Sdk.Serilog) | 0.1.0 | Flogger | Serilog sink for Flogger: logs over OpenTelemetry, and logged exceptions as Flo… |
| 2026-12-15 15:43:01 | [SharpDeps](https://www.nuget.org/packages/SharpDeps) | 1.0.0 | SharpDeps.Cli | Local C# code search and dependency analysis for AI coding agents. Use the Shar… |
| 2026-12-15 15:46:52 | [CleanOpcUA.NodeSetTxt](https://www.nuget.org/packages/CleanOpcUA.NodeSetTxt) | 3.0.0-alpha14 | Uwe Thomas | Package Description |
| 2026-12-15 15:46:55 | [Findx.Net](https://www.nuget.org/packages/Findx.Net) | 11.1.2026.1216 | Findx | Package Description |
| 2026-12-15 15:48:22 | [Tasselli.Presence.AspNetCore](https://www.nuget.org/packages/Tasselli.Presence.AspNetCore) | 0.35.0 | fabricators | Optional ASP.NET Core routes and realtime hub for Tasselli document presence. |
| 2026-12-15 15:59:59 | [Ybd.AbpLite.Serilog](https://www.nuget.org/packages/Ybd.AbpLite.Serilog) | 1.0.0 | ybd | 宿主 Serilog 日志配置约定：UseAbpLiteSerilog / AddAbpLiteSerilog 读取 Serilog 配置节（模板放在 Con… |
| 2026-12-15 16:06:33 | [MeghJs.MeghUI](https://www.nuget.org/packages/MeghJs.MeghUI) | 0.3.0 | MeghJs | Megh UI kit for WPF: the futuristic Megh look (glass, neon Megh blues), dark an… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
