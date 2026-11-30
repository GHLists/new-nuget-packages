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

## Latest list — 2026-11-30 17:23 UTC

New packages created between 2026-11-30 16:18 UTC and 2026-11-30 17:23 UTC.

[Full CSV](data/new-nuget-packages-2026-11-30T17-23-07-580667Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-11-30 16:22:16 | [PhexToken](https://www.nuget.org/packages/PhexToken) | 1.0.0 | kallioderso | C# BPE Tokenizer for Normal use, File use and Console use |
| 2026-11-30 16:23:41 | [Honua.Sdk.Coverages](https://www.nuget.org/packages/Honua.Sdk.Coverages) | 5.4.0 | Honua | OGC API Coverages and WCS 2.0 client SDK for Honua Server |
| 2026-11-30 16:30:46 | [Moonad.Units](https://www.nuget.org/packages/Moonad.Units) | 0.1.0 | William Santos | F#'s units of measure for C#: compile-time, zero-cost unit checking |
| 2026-11-30 16:31:29 | [TervForge.HtmlRenderer](https://www.nuget.org/packages/TervForge.HtmlRenderer) | 0.11.2 | TervForge | Backend-neutral HTML and CSS layout and display lists for .NET 10. |
| 2026-11-30 16:32:46 | [HFL.Device.Transfer](https://www.nuget.org/packages/HFL.Device.Transfer) | 1.0.0 | HFL | HFL单片机数据转发类 |
| 2026-11-30 16:37:19 | [uSync.FolderChecks](https://www.nuget.org/packages/uSync.FolderChecks) | 18.3.4 | Kevin Jump | Offline checks for a uSync folder (merge conflicts, invalid xml, key and alias… |
| 2026-11-30 16:51:40 | [Paradigm.Enterprise.Templates.WebApi](https://www.nuget.org/packages/Paradigm.Enterprise.Templates.WebApi) | 1.1.2 | Miracle Devs | A layered Paradigm.Enterprise Web API solution with NuGet Central Package Manag… |
| 2026-11-30 16:56:43 | [ElElIsrael.Domain](https://www.nuget.org/packages/ElElIsrael.Domain) | 1.0.3 | El-El-Israel | Domain library for El-El-Israel training bank (ILS ledger value objects and rul… |
| 2026-11-30 16:56:47 | [ElElIsrael.Portfolio.Client](https://www.nuget.org/packages/ElElIsrael.Portfolio.Client) | 1.0.3 | El-El-Israel | Typed HTTP client for the El-El-Israel Portfolio valuation service. |
| 2026-11-30 17:00:58 | [Honua.Sdk.AI](https://www.nuget.org/packages/Honua.Sdk.AI) | 5.4.0 | Honua | AOT-safe Microsoft.Extensions.AI and MCP tool adapters with safety guardrails f… |
| 2026-11-30 17:01:03 | [Honua.Sdk.Arrow](https://www.nuget.org/packages/Honua.Sdk.Arrow) | 5.4.0 | Honua | Opt-in Apache Arrow columnar streaming extensions for Honua OGC API Features an… |
| 2026-11-30 17:01:38 | [Honua.Sdk.Cog](https://www.nuget.org/packages/Honua.Sdk.Cog) | 5.4.0 | Honua | Cloud-Optimized GeoTIFF (COG) managed tile client and bounded HTTP Range sessio… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
