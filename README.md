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

## Latest list — 2026-12-20 08:22 UTC

New packages created between 2026-12-20 07:20 UTC and 2026-12-20 08:22 UTC.

[Full CSV](data/new-nuget-packages-2026-12-20T08-22-43-911813Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-20 07:22:10 | [Placebo.Analyzers](https://www.nuget.org/packages/Placebo.Analyzers) | 0.2.1 | Anıl Düz | Roslyn analyzers that catch placebo tests: tests that pass no matter what the c… |
| 2026-12-20 07:22:13 | [Contractual](https://www.nuget.org/packages/Contractual) | 0.1.1 | Anıl Düz | Contract tests for IChatClient and IEmbeddingGenerator implementations (Microso… |
| 2026-12-20 07:22:32 | [Parlance](https://www.nuget.org/packages/Parlance) | 0.1.1 | Anıl Düz | Checks that LLM output actually fits the locale you asked for: catches formal/i… |
| 2026-12-20 07:22:32 | [Parlance.Cli](https://www.nuget.org/packages/Parlance.Cli) | 0.1.1 | Anıl Düz | Command line checker for translated and LLM-generated text: formal/informal add… |
| 2026-12-20 07:43:38 | [CommServices.Helper](https://www.nuget.org/packages/CommServices.Helper) | 1.0.0 | Communication.Helper | Helper functions for communication tasks |
| 2026-12-20 07:45:17 | [Weilan.AIStudio](https://www.nuget.org/packages/Weilan.AIStudio) | 1.0.0 | Weilan | 面向 ASP.NET Core 的中文 AI 内容与网页工作台，支持独立使用、现有站点集成和纯 API 模式。 |
| 2026-12-20 07:48:39 | [VpmListingGenerator](https://www.nuget.org/packages/VpmListingGenerator) | 0.1.0 | Misaka-L | CLI tool that aggregates VPM/UPM package ZIPs into a deterministic VPM reposito… |
| 2026-12-20 07:49:14 | [PostmanRunner.Tool](https://www.nuget.org/packages/PostmanRunner.Tool) | 0.3.0 | Stef Heyenrath | A command-line tool for running APIs from Postman collections. |
| 2026-12-20 07:58:58 | [Mafesoft.Logging.Ostrakon.Http](https://www.nuget.org/packages/Mafesoft.Logging.Ostrakon.Http) | 1.1.0 | Federico Mazzanti | HTTP target for Ostrakon: POSTs the logs, one gzip-compressed JSON array per ba… |
| 2026-12-20 07:58:59 | [Mafesoft.Logging.Ostrakon.Maui](https://www.nuget.org/packages/Mafesoft.Logging.Ostrakon.Maui) | 1.1.0 | Federico Mazzanti | .NET MAUI support for Ostrakon: UseMauiDefaults() writes to the app data folder… |
| 2026-12-20 08:00:49 | [Rumbu.Build](https://www.nuget.org/packages/Rumbu.Build) | 0.1.0 | rumbu13 | Shared build settings (nullable, analyzers, CI strictness, package metadata). |
| 2026-12-20 08:11:30 | [Avatcado](https://www.nuget.org/packages/Avatcado) | 0.1.0 | Remco de Jongh | Official async .NET client for Avatcado VAT, GST, EORI, rates, batches and sign… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
