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

## Latest list — 2026-12-19 12:20 UTC

New packages created between 2026-12-19 11:19 UTC and 2026-12-19 12:20 UTC.

[Full CSV](data/new-nuget-packages-2026-12-19T12-20-49-057248Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-19 11:19:39 | [Cormak.3D](https://www.nuget.org/packages/Cormak.3D) | 1.0.0 | Cormak | Turn product photos or text into GLB models with the Cormak Image to 3D API for… |
| 2026-12-19 11:23:25 | [ITSA.Extensions](https://www.nuget.org/packages/ITSA.Extensions) | 1.0.0 | ITSA | A collection of extension methods for formatting, parsing, and converting DateT… |
| 2026-12-19 11:26:28 | [ITSA.Logging](https://www.nuget.org/packages/ITSA.Logging) | 1.0.0 | ITSA | A simple ILogger provider that writes structured logs to SQL Server and daily r… |
| 2026-12-19 11:31:27 | [ITSA.RateLimit](https://www.nuget.org/packages/ITSA.RateLimit) | 1.0.0 | ITISA | A lightweight rate limiting library for ASP.NET Core MVC and Razor Pages applic… |
| 2026-12-19 11:34:57 | [WobblyLife.Interop](https://www.nuget.org/packages/WobblyLife.Interop) | 1.2.0 | Wobbly-CWAN | Compile references for Wobbly Life mods on PC Game Pass (IL2CPP): the game's in… |
| 2026-12-19 11:35:22 | [WobblyCWAN.Sdk](https://www.nuget.org/packages/WobblyCWAN.Sdk) | 0.2.0 | Wobbly-CWAN | MSBuild SDK for Wobbly Life BepInEx mods: one project builds the Steam (Mono, B… |
| 2026-12-19 11:51:50 | [Kappie.Core.MVVM.Charts](https://www.nuget.org/packages/Kappie.Core.MVVM.Charts) | 1.5.0 | Kamil Pietraszko | Provides WinUI-free MVVM view models, observable chart series contracts, and ch… |
| 2026-12-19 11:51:55 | [Kappie.Core.WinUI.Charts](https://www.nuget.org/packages/Kappie.Core.WinUI.Charts) | 1.5.0 | Kamil Pietraszko | Provides native WinUI 3 data visualization and chart controls, starting with St… |
| 2026-12-19 11:54:41 | [Bagojikop.Dss.Reporting.Kafka](https://www.nuget.org/packages/Bagojikop.Dss.Reporting.Kafka) | 0.1.53 | Dss.Reporting.Kafka | Optional Kafka workers for DSS Reporting progressive sessions. |
| 2026-12-19 11:55:20 | [Bagojikop.Dss.Reporting.Redis](https://www.nuget.org/packages/Bagojikop.Dss.Reporting.Redis) | 0.1.53 | Dss.Reporting.Redis | Optional Redis dataset cache for DSS Reporting progressive previews. |
| 2026-12-19 11:56:51 | [Ritsu.Analyzers](https://www.nuget.org/packages/Ritsu.Analyzers) | 0.1.0 | ryuchan00 | Custom Roslyn analyzers that enforce team conventions, starting with rules that… |
| 2026-12-19 11:57:00 | [Bagojikop.Dss.Reporting.Worker](https://www.nuget.org/packages/Bagojikop.Dss.Reporting.Worker) | 0.1.53 | Dss.Reporting.Worker | Standalone DSS Reporting worker for Kafka preview sessions, rendering and expor… |
| 2026-12-19 11:57:16 | [ToolUp.AIProviders.SelfHosted](https://www.nuget.org/packages/ToolUp.AIProviders.SelfHosted) | 0.40.12 | Andrew J. Willshire | IAIProvider for a chat-completions model server the deployment runs itself. Kno… |
| 2026-12-19 12:01:11 | [NTgCalls](https://www.nuget.org/packages/NTgCalls) | 1.0.0 | NTgCalls.Bindings | A Native Implementation of Telegram Calls in a seamless way (.NET bindings). |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
