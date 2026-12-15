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

## Latest list — 2026-12-15 18:20 UTC

New packages created between 2026-12-15 17:19 UTC and 2026-12-15 18:20 UTC.

[Full CSV](data/new-nuget-packages-2026-12-15T18-20-33-558379Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-15 17:32:03 | [Skathi.Runtime.osx-arm64](https://www.nuget.org/packages/Skathi.Runtime.osx-arm64) | 0.13.0 | Skathi | Prebuilt Skathi desktop and development engines for osx-arm64. |
| 2026-12-15 17:32:07 | [Skathi.Runtime.win-x64](https://www.nuget.org/packages/Skathi.Runtime.win-x64) | 0.13.0 | Skathi | Prebuilt Skathi desktop and development engines for win-x64. |
| 2026-12-15 17:32:14 | [Skathi.Runtime.linux-x64](https://www.nuget.org/packages/Skathi.Runtime.linux-x64) | 0.13.0 | Skathi | Prebuilt Skathi desktop and development engines for linux-x64. |
| 2026-12-15 17:32:21 | [Skathi.Runtime.linux-arm64](https://www.nuget.org/packages/Skathi.Runtime.linux-arm64) | 0.13.0 | Skathi | Prebuilt Skathi desktop and development engines for linux-arm64. |
| 2026-12-15 17:32:21 | [Skathi.Hosting](https://www.nuget.org/packages/Skathi.Hosting) | 0.13.0 | Skathi | Skathi Generic Host integration, native module generator and build targets. |
| 2026-12-15 17:33:31 | [SkyEditor.CtrToolkit](https://www.nuget.org/packages/SkyEditor.CtrToolkit) | 3.0.1 | SkyEditor.CtrToolkit | Library for opening and editing Nintendo 3DS ROM files |
| 2026-12-15 17:34:30 | [AlibabaCloud.SDK.AccessAnalyzer20240201](https://www.nuget.org/packages/AlibabaCloud.SDK.AccessAnalyzer20240201) | 1.0.0 | Alibaba Cloud | Alibaba Cloud AccessAnalyzer (20240201) SDK Library for .NET |
| 2026-12-15 17:41:58 | [Crela.License](https://www.nuget.org/packages/Crela.License) | 1.2.0 | Crela | License verification SDK for Crela marketplace tools (.NET, Unity). Reads the J… |
| 2026-12-15 17:43:23 | [ZipLogger.BotProtection.AspNetCore](https://www.nuget.org/packages/ZipLogger.BotProtection.AspNetCore) | 1.0.1 | Ahaliav Fox | Server-side Bot Protection for ASP.NET Core on ZipLogger: middleware that enfor… |
| 2026-12-15 17:43:35 | [Oznerol-Logan-Gman.GameTools](https://www.nuget.org/packages/Oznerol-Logan-Gman.GameTools) | 1.0.0 | Oznerol-Logan-Gman | Game utilities for instructional use. |
| 2026-12-15 17:50:53 | [Taskferry.Generator](https://www.nuget.org/packages/Taskferry.Generator) | 0.1.0 | redd34 | Roslyn source generator for taskferry: turns the #[dotnet_export] bindings mani… |
| 2026-12-15 17:50:53 | [Taskferry.Runtime](https://www.nuget.org/packages/Taskferry.Runtime) | 0.1.0 | redd34 | Runtime for taskferry: NativeAOT-compatible bridge from async Rust (Tokio, Stre… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
