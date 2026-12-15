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

## Latest list — 2026-12-15 12:21 UTC

New packages created between 2026-12-15 11:19 UTC and 2026-12-15 12:21 UTC.

[Full CSV](data/new-nuget-packages-2026-12-15T12-21-30-358368Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-15 11:22:06 | [Respect.CommandLine.Process](https://www.nuget.org/packages/Respect.CommandLine.Process) | 0.2.0 | Respect | Optional out-of-process command transport for Respect.CommandLine. Runs command… |
| 2026-12-15 11:24:22 | [AwAUI.Extensions.Hosting](https://www.nuget.org/packages/AwAUI.Extensions.Hosting) | 0.2.18 | AwAUI | Zero-dependency, reflection-free dependency injection and application hosting b… |
| 2026-12-15 11:24:36 | [AwAUI.Localization](https://www.nuget.org/packages/AwAUI.Localization) | 0.2.18 | AwAUI | Official modular localization core for AwAUI: pluggable sources, culture fallba… |
| 2026-12-15 11:24:37 | [AwAUI.Localization.Json](https://www.nuget.org/packages/AwAUI.Localization.Json) | 0.2.18 | AwAUI | JSON localization format for AwAUI: loads nested JSON objects (flattened to dot… |
| 2026-12-15 11:24:39 | [AwAUI.Localization.Po](https://www.nuget.org/packages/AwAUI.Localization.Po) | 0.2.18 | AwAUI | GNU gettext .po localization format for AwAUI: msgctxt, plural forms with Plura… |
| 2026-12-15 11:24:40 | [AwAUI.Localization.Xml](https://www.nuget.org/packages/AwAUI.Localization.Xml) | 0.2.18 | AwAUI | XML localization format for AwAUI: Android-style resources (string/plurals/stri… |
| 2026-12-15 11:24:45 | [AwAUI.Media.Browser](https://www.nuget.org/packages/AwAUI.Media.Browser) | 0.2.18 | AwAUI | AwAUI Media backend for browser WebAssembly applications. |
| 2026-12-15 11:25:20 | [AwAUI.WebView.Browser](https://www.nuget.org/packages/AwAUI.WebView.Browser) | 0.2.18 | AwAUI | AwAUI WebView backend for browser WebAssembly applications. |
| 2026-12-15 11:30:59 | [Beep.Converter](https://www.nuget.org/packages/Beep.Converter) | 1.0.0 | Beep.Converter | Package Description |
| 2026-12-15 11:31:15 | [E2E.Bidi](https://www.nuget.org/packages/E2E.Bidi) | 0.13.0 | hardkoded | Experimental WebDriver BiDi browser engine for the community .NET port of the e… |
| 2026-12-15 11:31:16 | [E2E.Bidi.XUnit.V3](https://www.nuget.org/packages/E2E.Bidi.XUnit.V3) | 0.13.0 | hardkoded | BidiTest for the E2E .NET port: a ready base class that drives a browser throug… |
| 2026-12-15 11:31:20 | [E2E.Bidi.NUnit](https://www.nuget.org/packages/E2E.Bidi.NUnit) | 0.13.0 | hardkoded | BidiTest for the E2E .NET port: a ready base class that drives a browser throug… |
| 2026-12-15 11:31:21 | [E2E.Bidi.TUnit](https://www.nuget.org/packages/E2E.Bidi.TUnit) | 0.13.0 | hardkoded | BidiTest for the E2E .NET port: a ready base class that drives a browser throug… |
| 2026-12-15 11:31:29 | [Hyperfluid](https://www.nuget.org/packages/Hyperfluid) | 0.19.0 | Nudibranches | Hyperfluid API client |
| 2026-12-15 11:44:00 | [ApiShape.Core](https://www.nuget.org/packages/ApiShape.Core) | 1.0.0 | lttruc1402 | Field selection for .NET objects: shape a response from an expression such as "… |
| 2026-12-15 11:44:00 | [ApiShape.AspNetCore](https://www.nuget.org/packages/ApiShape.AspNetCore) | 1.0.0 | lttruc1402 | ASP.NET Core integration for ApiShape: ?fields= partial responses for minimal A… |
| 2026-12-15 11:44:26 | [SrtsNetLayer.Analyzers](https://www.nuget.org/packages/SrtsNetLayer.Analyzers) | 0.2.6 | Darcara | Analyzer for SignalR-TypeScript-NetLayer Server package |
| 2026-12-15 11:45:47 | [FleetFlow.Contracts](https://www.nuget.org/packages/FleetFlow.Contracts) | 0.1.0 | Fariha Shahid | Versioned public event contracts and Kafka topic names for FleetFlow services. |
| 2026-12-15 11:45:49 | [FleetFlow.SharedKernel](https://www.nuget.org/packages/FleetFlow.SharedKernel) | 0.1.0 | Fariha Shahid | Dependency-free domain primitives (domain events) shared by FleetFlow service d… |
| 2026-12-15 11:57:11 | [Kuzmina5lab](https://www.nuget.org/packages/Kuzmina5lab) | 1.0.0 | Tanya | Package Description |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
