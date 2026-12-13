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

## Latest list — 2026-12-13 12:19 UTC

New packages created between 2026-12-13 11:20 UTC and 2026-12-13 12:19 UTC.

[Full CSV](data/new-nuget-packages-2026-12-13T12-19-20-201811Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-13 11:22:19 | [Timofeeva.Ekaterina.ComplexMath](https://www.nuget.org/packages/Timofeeva.Ekaterina.ComplexMath) | 1.0.0 | Timofeeva Ekaterina | Complex numbers library (lab 5): public API and internal helpers. |
| 2026-12-13 11:26:21 | [ReplayOps.Android.Binding](https://www.nuget.org/packages/ReplayOps.Android.Binding) | 0.5.0 | Cunda AI | Native binding of the ReplayOps Android SDK (ai.replayops:replayops-android 0.5… |
| 2026-12-13 11:26:24 | [ReplayOps.iOS.Binding](https://www.nuget.org/packages/ReplayOps.iOS.Binding) | 0.5.0 | Cunda AI | Native binding of the ReplayOps iOS SDK (ReplayOps.xcframework 0.5.0). Use Repl… |
| 2026-12-13 11:26:25 | [ReplayOps.Mobile](https://www.nuget.org/packages/ReplayOps.Mobile) | 0.5.0 | Cunda AI | ReplayOps for .NET for Android and .NET for iOS apps (MAUI included): session r… |
| 2026-12-13 11:26:27 | [ReplayOps.Maui](https://www.nuget.org/packages/ReplayOps.Maui) | 0.5.0 | Cunda AI | ReplayOps for .NET MAUI: one line in MauiProgram (builder.UseReplayOps) records… |
| 2026-12-13 11:39:37 | [MyChromelySdk.Templates](https://www.nuget.org/packages/MyChromelySdk.Templates) | 1.0.0 | MyChromelySdk.Templates | Package Description |
| 2026-12-13 11:40:14 | [MaterialsExam.Templates](https://www.nuget.org/packages/MaterialsExam.Templates) | 1.0.0 | MaterialsExam | Учебный проект C# WinForms с базой SQL Server и пошаговой инструкцией. |
| 2026-12-13 11:41:22 | [MyChromelySdk.Runtime](https://www.nuget.org/packages/MyChromelySdk.Runtime) | 1.0.0 | MyChromelySdk.Runtime | Package Description |
| 2026-12-13 11:42:21 | [AsyncAwaitAuditor.Mcp](https://www.nuget.org/packages/AsyncAwaitAuditor.Mcp) | 0.1.1 | Bilal Mehrban | Read-only Roslyn async/await analysis exposed as a STDIO MCP server: loads a .s… |
| 2026-12-13 12:04:12 | [EByte.Splicer.AspNetCore.Abstractions](https://www.nuget.org/packages/EByte.Splicer.AspNetCore.Abstractions) | 0.3.0 | EByte | The [SplicerWebPlugin] attribute, with which Splicer plug-ins describe their we… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
