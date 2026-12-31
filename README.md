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

## Latest list — 2026-12-31 03:18 UTC

New packages created between 2026-12-31 02:19 UTC and 2026-12-31 03:18 UTC.

[Full CSV](data/new-nuget-packages-2026-12-31T03-18-41-290601Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-31 02:23:03 | [Fortuitous](https://www.nuget.org/packages/Fortuitous) | 1.0.0 | Daniel Cooper | Deterministic pack opening for collectible card games: author cards, sets and p… |
| 2026-12-31 02:23:05 | [Fortuitous.Economy](https://www.nuget.org/packages/Fortuitous.Economy) | 1.0.0 | Daniel Cooper | What opening a Fortuitous pack costs: prices in your game's own currencies, and… |
| 2026-12-31 02:23:07 | [Fortuitous.Json](https://www.nuget.org/packages/Fortuitous.Json) | 1.0.0 | Daniel Cooper | Versioned JSON content schema for Fortuitous: load and write catalogues and pac… |
| 2026-12-31 02:23:08 | [Fortuitous.Scenarios](https://www.nuget.org/packages/Fortuitous.Scenarios) | 1.0.0 | Daniel Cooper | Drive a Fortuitous opening under stated conditions and assert what it did: scri… |
| 2026-12-31 02:23:10 | [Fortuitous.Minting](https://www.nuget.org/packages/Fortuitous.Minting) | 1.0.0 | Daniel Cooper | Numbers the copies of limited Fortuitous cards, such as #47 of 500. An immutabl… |
| 2026-12-31 02:23:11 | [Fortuitous.Storage](https://www.nuget.org/packages/Fortuitous.Storage) | 1.0.0 | Daniel Cooper | Save what a Fortuitous player owns, in your own EF Core DbContext: card counts,… |
| 2026-12-31 02:23:13 | [Fortuitous.Generators](https://www.nuget.org/packages/Fortuitous.Generators) | 1.0.0 | Daniel Cooper | Compile-time constants for Fortuitous content: point it at a JSON content docum… |
| 2026-12-31 02:27:29 | [TripleG3.P2P.Maui](https://www.nuget.org/packages/TripleG3.P2P.Maui) | 1.2.67 | Michael Puckett, II | Opt-in MAUI lifecycle integration for TripleG3.P2P. |
| 2026-12-31 02:33:20 | [ClickToHandler.Otlp](https://www.nuget.org/packages/ClickToHandler.Otlp) | 0.2.0 | lotus0000 | Internal OTLP trace protobuf messages (opentelemetry-proto v1.5.0) shared by Cl… |
| 2026-12-31 02:33:22 | [ClickToHandler.AspNetCore](https://www.nuget.org/packages/ClickToHandler.AspNetCore) | 0.2.0 | lotus0000 | Development-only click-to-handler integration for ASP.NET Core. Reference it in… |
| 2026-12-31 02:33:24 | [ClickToHandler](https://www.nuget.org/packages/ClickToHandler) | 0.2.0 | lotus0000 | click-to-handler collector and viewer (local development tool). |
| 2026-12-31 02:36:27 | [Sevencat.Puredb.Freesql](https://www.nuget.org/packages/Sevencat.Puredb.Freesql) | 1.0.0 | Sevencat | Single-assembly FreeSql provider for PureDb native files, bundling PureDb core… |
| 2026-12-31 02:44:53 | [AtomUI.AgentDocs.Desktop](https://www.nuget.org/packages/AtomUI.AgentDocs.Desktop) | 6.4.2 | Qinware Technologies Ltd. | Offline API and component reference for AtomUI 6.4.2 for coding agents. |
| 2026-12-31 02:48:29 | [GPAL.Runner](https://www.nuget.org/packages/GPAL.Runner) | 1.0.0 | Software Decisions, Inc. | Run a GPAL workflow without building it. Give GPAL.Runner a workflow as text an… |
| 2026-12-31 03:05:27 | [McpSecurity.Analyzers](https://www.nuget.org/packages/McpSecurity.Analyzers) | 0.1.1 | Srinivas Bhogavalli | Build-time security checks for MCP servers written in C#: missing authorization… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
