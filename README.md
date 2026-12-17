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

## Latest list — 2026-12-17 07:22 UTC

New packages created between 2026-12-17 06:19 UTC and 2026-12-17 07:22 UTC.

[Full CSV](data/new-nuget-packages-2026-12-17T07-22-52-577998Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-17 06:37:08 | [CSharp_Script](https://www.nuget.org/packages/CSharp_Script) | 1.0.0 | IT4 (@it4a) | A clean, concise, scripting-style C# utility framework. |
| 2026-12-17 06:38:46 | [CSharp_Script.Raylib](https://www.nuget.org/packages/CSharp_Script.Raylib) | 1.0.0 | IT4 (@it4a) | Clean, concise, scripting-style C# wrapper for Raylib-cs with minimal overhead. |
| 2026-12-17 06:50:54 | [TCIS.Logging.Enrollment](https://www.nuget.org/packages/TCIS.Logging.Enrollment) | 1.6.5 | TCIS Core Community and Contr… | Backend-only signed authorization tickets for TCIS device enrollment. |
| 2026-12-17 06:52:30 | [Milvasoft.Templates.Fulow](https://www.nuget.org/packages/Milvasoft.Templates.Fulow) | 11.5.0 | Milvasoft Corporation | Project templates for Fulow Workers |
| 2026-12-17 06:52:38 | [Milvasoft.Fulow.Sdk.Worker.Quartz](https://www.nuget.org/packages/Milvasoft.Fulow.Sdk.Worker.Quartz) | 11.11.0 | Milvasoft Corporation | Quartz.NET integration for Fulow Worker SDK. |
| 2026-12-17 06:52:38 | [Milvasoft.Fulow.Sdk](https://www.nuget.org/packages/Milvasoft.Fulow.Sdk) | 11.11.0 | Milvasoft Corporation | Core SDK for Fulow Scheduler - Domain models and shared types. |
| 2026-12-17 06:52:41 | [Milvasoft.Fulow.Sdk.Worker](https://www.nuget.org/packages/Milvasoft.Fulow.Sdk.Worker) | 11.11.0 | Milvasoft Corporation | Worker SDK for Fulow Scheduler. |
| 2026-12-17 06:53:01 | [Milvasoft.Fulow.Sdk.Worker.Hangfire](https://www.nuget.org/packages/Milvasoft.Fulow.Sdk.Worker.Hangfire) | 11.11.0 | Milvasoft Corporation | Hangfire integration for Fulow Worker SDK. |
| 2026-12-17 06:54:42 | [CiplNew.BugTracking](https://www.nuget.org/packages/CiplNew.BugTracking) | 1.0.0 | ajithkumar.a | Report ASP.NET Core exceptions to the AppRadar ingest API. |
| 2026-12-17 06:55:45 | [Latiprimere.Documents.Designer](https://www.nuget.org/packages/Latiprimere.Documents.Designer) | 11.0.15-preview | Latiprimere contributors | A visual designer for Latiprimere's documents and templates, as an Avalonia con… |
| 2026-12-17 06:58:14 | [BBDownNext](https://www.nuget.org/packages/BBDownNext) | 2.3.3 | BBDown | BBDown 是一个免费且便捷高效的哔哩哔哩下载/解析软件 |
| 2026-12-17 06:58:15 | [BBDownNext.Core](https://www.nuget.org/packages/BBDownNext.Core) | 2.3.3 | KaiHuaDou | 哔哩哔哩下载核心：解析、下载、混流、直播录制、登录、字幕与弹幕，可嵌入其他 .NET 项目 |
| 2026-12-17 07:00:15 | [EarthRestored.MCEPatcher.Core](https://www.nuget.org/packages/EarthRestored.MCEPatcher.Core) | 1.8.0 | BitcoderCZ | Core APK and IPA patching library for Minecraft Earth. |
| 2026-12-17 07:00:17 | [EarthRestored.MCEPatcher.Blazor](https://www.nuget.org/packages/EarthRestored.MCEPatcher.Blazor) | 1.8.0 | BitcoderCZ | Headless client-side Blazor WebAssembly APK and IPA patcher for Minecraft Earth… |
| 2026-12-17 07:05:30 | [Resto.Front.Api.V10Preview4](https://www.nuget.org/packages/Resto.Front.Api.V10Preview4) | 9.8.2063-alpha | iiko | This library allows you to develop plugins to extend functionality and change b… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
