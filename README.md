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

## Latest list — 2026-12-07 04:19 UTC

New packages created between 2026-12-07 03:20 UTC and 2026-12-07 04:19 UTC.

[Full CSV](data/new-nuget-packages-2026-12-07T04-19-39-725729Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-07 03:33:45 | [Honua.Mobile.Sdk](https://www.nuget.org/packages/Honua.Mobile.Sdk) | 0.1.0 | Honua | Core mobile client for Honua feature queries, edits, scenes, and gRPC transport. |
| 2026-12-07 03:33:47 | [Honua.Mobile.Offline](https://www.nuget.org/packages/Honua.Mobile.Offline) | 0.1.0 | Honua | Offline GeoPackage storage, sync queue, map area downloads, and conflict handli… |
| 2026-12-07 03:33:48 | [Honua.Mobile.Maui](https://www.nuget.org/packages/Honua.Mobile.Maui) | 0.1.0 | Honua | MAUI dependency-injection extensions and mobile integration helpers for Honua m… |
| 2026-12-07 03:33:50 | [Honua.Mobile.Maui.Maps](https://www.nuget.org/packages/Honua.Mobile.Maui.Maps) | 0.1.0 | Honua | Cross-platform .NET MAUI map control, reactive map controller, NativeAOT bridge… |
| 2026-12-07 03:33:51 | [Honua.Mobile.Offline.Tasks](https://www.nuget.org/packages/Honua.Mobile.Offline.Tasks) | 0.1.0 | Honua | Offline assigned work and durable asset request replay for Honua field applicat… |
| 2026-12-07 03:50:04 | [DemaConsulting.Plexus](https://www.nuget.org/packages/DemaConsulting.Plexus) | 0.1.0 | DEMA Consulting | A UI-free .NET library for building and editing node-based block diagrams with… |
| 2026-12-07 03:50:05 | [DemaConsulting.Plexus.Avalonia](https://www.nuget.org/packages/DemaConsulting.Plexus.Avalonia) | 0.1.0 | DEMA Consulting | Avalonia editor control for Plexus node-based diagrams. |
| 2026-12-07 03:50:05 | [DemaConsulting.Plexus.Avalonia.PropertyGrid](https://www.nuget.org/packages/DemaConsulting.Plexus.Avalonia.PropertyGrid) | 0.1.0 | DEMA Consulting | Generic, annotation-driven property grid for Avalonia: shows and edits any anno… |
| 2026-12-07 03:50:06 | [DemaConsulting.Plexus.Rendering](https://www.nuget.org/packages/DemaConsulting.Plexus.Rendering) | 0.1.0 | DEMA Consulting | Headless PNG renderer for Plexus node-based diagrams, built on CanvasNet. |
| 2026-12-07 03:54:22 | [Krackend.Sagas.Orchestrations.Runtime.Gossip.CrowCast](https://www.nuget.org/packages/Krackend.Sagas.Orchestrations.Runtime.Gossip.CrowCast) | 6.6.0 | Elysium Coding | CrowCast replica membership and coalesced gossip adapter for Krackend saga orch… |
| 2026-12-07 03:54:33 | [Krackend.Sagas.Orchestrations.WebUI.Roadmaps](https://www.nuget.org/packages/Krackend.Sagas.Orchestrations.WebUI.Roadmaps) | 6.6.0 | Elysium Coding | Shared orchestration roadmap visualization and authoring components for Kracken… |
| 2026-12-07 03:54:44 | [CheeseSolutions.Sdk](https://www.nuget.org/packages/CheeseSolutions.Sdk) | 0.1.0 | CheeseSolutions contributors | CheeseSolutions suite build settings, package baseline and IconGen. |
| 2026-12-07 04:00:10 | [Duxel.Fluent2](https://www.nuget.org/packages/Duxel.Fluent2) | 0.4.349 | dimohy | Optional Fluent 2 controls, themes and icon fonts for Duxel on Windows and Linu… |
| 2026-12-07 04:00:14 | [Duxel.Material3](https://www.nuget.org/packages/Duxel.Material3) | 0.4.349 | dimohy | Optional Material 3 widgets and themes for Duxel on Windows and Linux. Use the… |
| 2026-12-07 04:00:28 | [Duxel.FluentDsl](https://www.nuget.org/packages/Duxel.FluentDsl) | 0.4.349 | dimohy | Compile .duxel views for Duxel on Windows and Linux. Add a compatible widget pa… |
| 2026-12-07 04:03:54 | [DemaConsulting.AgentVision.Core](https://www.nuget.org/packages/DemaConsulting.AgentVision.Core) | 0.1.0 | DEMA Consulting | AgentVision library: low-latency webcam capture for AI agents |
| 2026-12-07 04:03:55 | [DemaConsulting.AgentVision.Tool](https://www.nuget.org/packages/DemaConsulting.AgentVision.Tool) | 0.1.0 | DEMA Consulting | AgentVision command-line tool: low-latency webcam capture for AI agents |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
