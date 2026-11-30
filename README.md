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

## Latest list — 2026-11-30 12:19 UTC

New packages created between 2026-11-30 11:19 UTC and 2026-11-30 12:19 UTC.

[Full CSV](data/new-nuget-packages-2026-11-30T12-19-42-023208Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-11-30 11:19:23 | [SpatialFocus.Blazor.Micromark.Server.V8](https://www.nuget.org/packages/SpatialFocus.Blazor.Micromark.Server.V8) | 0.1.0 | Spatial Focus | Renders markdown on the server with micromark in V8, for static server renderin… |
| 2026-11-30 11:19:24 | [SpatialFocus.Blazor.Micromark](https://www.nuget.org/packages/SpatialFocus.Blazor.Micromark) | 0.1.0 | Spatial Focus | A Blazor component that renders markdown in the browser with micromark. |
| 2026-11-30 11:19:25 | [SpatialFocus.Blazor.Micromark.Server.Jint](https://www.nuget.org/packages/SpatialFocus.Blazor.Micromark.Server.Jint) | 0.1.0 | Spatial Focus | Renders markdown on the server with micromark in Jint, for static server render… |
| 2026-11-30 11:21:56 | [Flap.Console](https://www.nuget.org/packages/Flap.Console) | 0.0.2 | Devon Burriss | Pure, pipe-friendly ANSI colour styling for F# console apps. Native AOT and Fab… |
| 2026-11-30 11:32:53 | [Fajfield.Reports](https://www.nuget.org/packages/Fajfield.Reports) | 0.1.0 | Fajfield | Render invoices, statements and multi-page reports from Fajfield templates (.fj… |
| 2026-11-30 11:38:41 | [CitizenId.Outpost.Domain.Shared](https://www.nuget.org/packages/CitizenId.Outpost.Domain.Shared) | 2.2.0 | Citizen iD contributors | Shared RSI organization models and Citizen iD Outpost contracts. |
| 2026-11-30 11:39:01 | [TickerQ.Scripting](https://www.nuget.org/packages/TickerQ.Scripting) | 10.6.0 | Arcenox LLC | JavaScript functions for TickerQ: write, validate, test and publish scripts fro… |
| 2026-11-30 11:39:29 | [Nxa.Avalonia.Router](https://www.nuget.org/packages/Nxa.Avalonia.Router) | 0.1.0 | Nxa Lab | Routing and navigation utilities for Avalonia UI, including nested router suppo… |
| 2026-11-30 11:41:42 | [ApprovalAdministrationTool](https://www.nuget.org/packages/ApprovalAdministrationTool) | 1.2026.11.1 | Tony Dai | Empower your Approval Administration Functions: Delegate, Approve on behalf of… |
| 2026-11-30 11:54:11 | [FabricClientX.PowerBI](https://www.nuget.org/packages/FabricClientX.PowerBI) | 0.1.1 | Przemyslaw Klys | Typed Microsoft Power BI semantic-model and refresh workflows |
| 2026-11-30 11:54:16 | [FabricClientX.OfficeIMO](https://www.nuget.org/packages/FabricClientX.OfficeIMO) | 0.1.1 | Przemyslaw Klys | Optional OfficeIMO tabular-artifact workflows for Microsoft Fabric and Power BI |
| 2026-11-30 11:54:22 | [FabricClientX.Core](https://www.nuget.org/packages/FabricClientX.Core) | 0.1.1 | Przemyslaw Klys | Microsoft Fabric REST transport and shared control-plane contracts |
| 2026-11-30 11:55:40 | [GAWS.DocWriter](https://www.nuget.org/packages/GAWS.DocWriter) | 1.5.0 | Sujanto | Zero-dependency document generation for .NET: build one document model and save… |
| 2026-11-30 12:05:37 | [PANiXiDA.Core.Backend.CodeGenerator](https://www.nuget.org/packages/PANiXiDA.Core.Backend.CodeGenerator) | 1.0.2 | PANiXiDA | A Scriban-based code generator that scaffolds editable C# CRUD code for .NET ba… |
| 2026-11-30 12:11:00 | [Resilion.Chaos](https://www.nuget.org/packages/Resilion.Chaos) | 1.0.0 | FreakyAli | Chaos engineering strategies for Resilion. Inject faults, outcomes, latency and… |
| 2026-11-30 12:11:08 | [Resilion.Http](https://www.nuget.org/packages/Resilion.Http) | 1.0.0 | FreakyAli | HttpClient and IHttpClientFactory resilience for Resilion. AddStandardResilienc… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
