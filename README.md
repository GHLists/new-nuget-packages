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

## Latest list — 2027-01-01 20:21 UTC

New packages created between 2027-01-01 19:22 UTC and 2027-01-01 20:21 UTC.

[Full CSV](data/new-nuget-packages-2027-01-01T20-21-49-77062Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2027-01-01 19:35:56 | [DrawnUi.Android.Add3d](https://www.nuget.org/packages/DrawnUi.Android.Add3d) | 11.0.1 | Nick Kovalsky aka AppoMobi an… | 3D models in a DrawnUI screen of an Android app, no MAUI needed: glTF scenes wi… |
| 2027-01-01 19:36:30 | [DrawnUi.MacCatalyst.Add3d](https://www.nuget.org/packages/DrawnUi.MacCatalyst.Add3d) | 11.0.1 | Nick Kovalsky aka AppoMobi an… | 3D models in a DrawnUI screen of a .NET Mac Catalyst app, no MAUI needed: glTF… |
| 2027-01-01 19:37:14 | [DrawnUi.MacOS.Add3d](https://www.nuget.org/packages/DrawnUi.MacOS.Add3d) | 11.0.1 | Nick Kovalsky aka AppoMobi an… | 3D models in a DrawnUI screen of a native macOS (AppKit) app, no MAUI needed: g… |
| 2027-01-01 19:38:30 | [SeedCopilot.Mcp](https://www.nuget.org/packages/SeedCopilot.Mcp) | 0.1.0-beta | aarbla01 | One-shot, ledger-tracked content seed migrations exposed as an MCP server. |
| 2027-01-01 19:38:31 | [DrawnUi.iOS.Add3d](https://www.nuget.org/packages/DrawnUi.iOS.Add3d) | 11.0.1 | Nick Kovalsky aka AppoMobi an… | 3D models in a DrawnUI screen of an iOS app, no MAUI needed: glTF scenes with s… |
| 2027-01-01 19:38:45 | [SignalKNet.Core.Contracts](https://www.nuget.org/packages/SignalKNet.Core.Contracts) | 0.1.1 | SignalKNet Contributors | Configuration contracts and Signal K path matching for SignalKNet. |
| 2027-01-01 19:44:37 | [Bielu.Microservices.Orchestrator.Gateway.Contracts](https://www.nuget.org/packages/Bielu.Microservices.Orchestrator.Gateway.Contracts) | 1.1.0 | bielu | Bielu.Microservices.Orchestrator.Gateway.Contracts - Shared models for gateway… |
| 2027-01-01 19:44:38 | [Bielu.Microservices.Orchestrator.Gateway.Registration](https://www.nuget.org/packages/Bielu.Microservices.Orchestrator.Gateway.Registration) | 1.1.0 | bielu | Bielu.Microservices.Orchestrator.Gateway.Registration - Client library for auto… |
| 2027-01-01 19:47:28 | [RapidClustering.KMedoids](https://www.nuget.org/packages/RapidClustering.KMedoids) | 0.1.0 | Thobias Bonnard | k-medoids clustering for large data sets, with any distance function and a memo… |
| 2027-01-01 19:55:11 | [SignalKNet.Core.State](https://www.nuget.org/packages/SignalKNet.Core.State) | 0.1.1 | SignalKNet Contributors | Signal K state tree, source metadata and embedded metadata defaults for SignalK… |
| 2027-01-01 19:55:13 | [SignalKNet.Core.Pipeline](https://www.nuget.org/packages/SignalKNet.Core.Pipeline) | 0.1.1 | SignalKNet Contributors | Signal K delta processing, source priorities and filtering for SignalKNet. |
| 2027-01-01 19:55:14 | [SignalKNet.Plugin.Sdk](https://www.nuget.org/packages/SignalKNet.Plugin.Sdk) | 0.1.1 | SignalKNet Contributors | Build native .NET 10 plugins for the SignalKNet server. |
| 2027-01-01 19:58:21 | [Snippets.SizeCatalog](https://www.nuget.org/packages/Snippets.SizeCatalog) | 1.5.1 | Snippets.SizeCatalog | Parallel file and recursive directory size inventories backed by SQLite. |
| 2027-01-01 19:58:38 | [Snippets.SizeCatalog.Viewer](https://www.nuget.org/packages/Snippets.SizeCatalog.Viewer) | 1.5.1 | SizeCatalog.Viewer | Explore SizeCatalog SQLite inventories by device, directory and file. |
| 2027-01-01 20:02:12 | [LiteDS.Tokens](https://www.nuget.org/packages/LiteDS.Tokens) | 0.0.3 | Rahman Haryanto | Lite Design System tokens for WinUI 3: colors and brushes in Light and Dark, sp… |
| 2027-01-01 20:02:14 | [LiteDS.Components](https://www.nuget.org/packages/LiteDS.Components) | 0.0.3 | Rahman Haryanto | Lite Design System components for WinUI 3: the system controls in Lite colors,… |
| 2027-01-01 20:02:16 | [LiteDS.Blocks](https://www.nuget.org/packages/LiteDS.Blocks) | 0.0.3 | Rahman Haryanto | Lite Design System blocks for WinUI 3: 110 ready screens and dialogs such as si… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
