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

## Latest list — 2026-12-08 17:20 UTC

New packages created between 2026-12-08 16:18 UTC and 2026-12-08 17:20 UTC.

[Full CSV](data/new-nuget-packages-2026-12-08T17-20-36-845935Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-08 16:18:56 | [Sigill.Sdk.McpGateway](https://www.nuget.org/packages/Sigill.Sdk.McpGateway) | 0.17.0 | Sigill | sigill-mcp-gateway: a stdio MCP gateway that puts the Sigill SDK's policy guard… |
| 2026-12-08 16:19:18 | [Shiny.Speech.Parakeet](https://www.nuget.org/packages/Shiny.Speech.Parakeet) | 4.0.0 | Allan Ritchie | Shiny Speech Parakeet - on-device, offline speech-to-text and audio file transc… |
| 2026-12-08 16:19:19 | [Shiny.Speech.Whisper](https://www.nuget.org/packages/Shiny.Speech.Whisper) | 4.0.0 | Allan Ritchie | Shiny Speech Whisper - on-device, offline speech-to-text and audio file transcr… |
| 2026-12-08 16:19:31 | [SSH.ToolImages](https://www.nuget.org/packages/SSH.ToolImages) | 1.0.0 | ssh Development UG | Load TDM DXF Files and Convert it to SVG. |
| 2026-12-08 16:21:10 | [YP.Ops](https://www.nuget.org/packages/YP.Ops) | 1.0.0 | YP.Ops | 可嵌入任意 .NET 项目的单一运维包：定时调度、文件/数据库备份还原、本地存储、保留清理、执行记录，以及 ASP.NET Core 健康检查、诊断端点与单页… |
| 2026-12-08 16:25:32 | [Malib](https://www.nuget.org/packages/Malib) | 0.1.0 | Malib | .NET bindings for the Malib token and grammar-aware source analysis and transfo… |
| 2026-12-08 16:44:40 | [Vinoc.Omni](https://www.nuget.org/packages/Vinoc.Omni) | 1.3.0 | Vinoc | Official .NET SDK for the Vinoc Omni API: SMS, numbers, lookups, verification a… |
| 2026-12-08 16:46:53 | [WatchTower15](https://www.nuget.org/packages/WatchTower15) | 1.0.0 | WatchTower15 | The WatchTower15 SDK for .NET: the public REST API, custom-metric and log inges… |
| 2026-12-08 16:46:55 | [WatchTower15.Extensions.Hosting](https://www.nuget.org/packages/WatchTower15.Extensions.Hosting) | 1.0.0 | WatchTower15 | WatchTower15 for ASP.NET Core and Worker Services: services.AddWatchTower15(…),… |
| 2026-12-08 16:46:57 | [WatchTower15.Serilog](https://www.nuget.org/packages/WatchTower15.Serilog) | 1.0.0 | WatchTower15 | A Serilog 4 batched sink for WatchTower15 log ingest: WriteTo.WatchTower15(…),… |
| 2026-12-08 16:48:28 | [strelton](https://www.nuget.org/packages/strelton) | 0.0.1 | Strelton | Error tracking and application monitoring. |
| 2026-12-08 16:50:11 | [ArielEspinoza.Results.FluentValidation](https://www.nuget.org/packages/ArielEspinoza.Results.FluentValidation) | 1.0.0 | Ariel Espinoza | Automatic FluentValidation endpoint filter for Minimal APIs integrated with Ari… |
| 2026-12-08 16:50:12 | [ArielEspinoza.Results.AspNetCore](https://www.nuget.org/packages/ArielEspinoza.Results.AspNetCore) | 1.0.0 | Ariel Espinoza | Minimal API and ProblemDetails extensions for ArielEspinoza.Results |
| 2026-12-08 16:50:12 | [ArielEspinoza.Results](https://www.nuget.org/packages/ArielEspinoza.Results) | 1.0.0 | Ariel Espinoza | Light Implementaion Result Pattern with Smart Enums and validation errors suppo… |
| 2026-12-08 16:54:19 | [Trax.Scheduler.Sandbox.Launcher](https://www.nuget.org/packages/Trax.Scheduler.Sandbox.Launcher) | 1.73.0 | Theauxm | The sandbox launcher for Trax .NET: the one process that may start sandboxes: a… |
| 2026-12-08 16:54:20 | [Trax.Api.Auth.Tailscale](https://www.nuget.org/packages/Trax.Api.Auth.Tailscale) | 1.73.0 | Theauxm | Tailnet sign-in for the Trax .NET GraphQL API: reads Tailscale serve identity h… |
| 2026-12-08 16:56:54 | [web-shell](https://www.nuget.org/packages/web-shell) | 0.1.0-preview | WebShell | NativeAOT-compatible system WebView hosting for console applications. |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
