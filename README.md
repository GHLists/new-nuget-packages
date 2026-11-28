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

## Latest list — 2026-11-28 13:19 UTC

New packages created between 2026-11-28 12:21 UTC and 2026-11-28 13:19 UTC.

[Full CSV](data/new-nuget-packages-2026-11-28T13-19-18-922763Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-11-28 12:26:18 | [Arc4u.LicManager.Core.ServiceApi.Sdk](https://www.nuget.org/packages/Arc4u.LicManager.Core.ServiceApi.Sdk) | 2.2.0 | Gilles Flisch | Package Description |
| 2026-11-28 12:29:18 | [BusinessUnitHierarchySecurityStudio](https://www.nuget.org/packages/BusinessUnitHierarchySecurityStudio) | 1.0.1 | Apoorv Gupta | Enterprise-grade Business Unit hierarchy visualizer, user & team security audit… |
| 2026-11-28 12:29:35 | [WebResourceManagerStudio](https://www.nuget.org/packages/WebResourceManagerStudio) | 1.0.6 | Apoorv Gupta | Modern, high-performance WebResource Manager & Live Code Studio for Microsoft D… |
| 2026-11-28 12:30:06 | [EntitySecurityMatrixStudio](https://www.nuget.org/packages/EntitySecurityMatrixStudio) | 1.0.1 | Apoorv Gupta | Entity Security Matrix & Dataverse Access Studio for Microsoft Dataverse & Dyna… |
| 2026-11-28 12:30:18 | [FormVersionHistoryRollbackStudio](https://www.nuget.org/packages/FormVersionHistoryRollbackStudio) | 1.0.0 | Apoorv Gupta | Form Version History, Snapshot Timeline, Side-by-Side Visual Diff, and 1-Click… |
| 2026-11-28 12:30:34 | [FormJavaScriptEventInspector](https://www.nuget.org/packages/FormJavaScriptEventInspector) | 1.0.0 | Apoorv Gupta | Flat Event Matrix and 360° Dependency Inspector for Microsoft Dataverse & Dynam… |
| 2026-11-28 12:34:35 | [Reeve.Adapters.Protocol.MockGateway](https://www.nuget.org/packages/Reeve.Adapters.Protocol.MockGateway) | 1.0.0 | grzonu | Mock workload-gateway conformance fixtures for Reeve adapter and sidecar sessio… |
| 2026-11-28 12:34:36 | [Reeve.Contracts](https://www.nuget.org/packages/Reeve.Contracts) | 1.0.0 | grzonu | Shared DTOs and contract types of the Reeve platform, for plugin authors, front… |
| 2026-11-28 12:34:37 | [Reeve.PluginAbstractions](https://www.nuget.org/packages/Reeve.PluginAbstractions) | 1.0.0 | grzonu | Plugin authoring SDK for Reeve: the interfaces, attributes and base types a fir… |
| 2026-11-28 12:34:37 | [Reeve.Discovery.Contracts](https://www.nuget.org/packages/Reeve.Discovery.Contracts) | 1.0.0 | grzonu | Discovery contracts (discovered-device records, provider/matcher types) shared… |
| 2026-11-28 12:34:38 | [Reeve.Ble.Decoding](https://www.nuget.org/packages/Reeve.Ble.Decoding) | 1.0.0 | grzonu | Transport-agnostic BLE advertisement decode core: encrypted MiBeacon (0xFE95, A… |
| 2026-11-28 12:34:42 | [Reeve.PluginDev](https://www.nuget.org/packages/Reeve.PluginDev) | 1.0.0 | grzonu | Reeve plugin development tool: watches a plugin project, rebuilds on change, as… |
| 2026-11-28 12:34:43 | [Reeve.PluginAuthoring](https://www.nuget.org/packages/Reeve.PluginAuthoring) | 1.0.0 | grzonu | Convenience helpers for Reeve plugin authors (drivers): inbound vendor-to-canon… |
| 2026-11-28 12:34:43 | [Reeve.MatterBridge.Protocol](https://www.nuget.org/packages/Reeve.MatterBridge.Protocol) | 1.0.0 | grzonu | Message records, topic helpers and session-frame mappings shared by the Reeve b… |
| 2026-11-28 12:34:44 | [Reeve.Adapters.Protocol](https://www.nuget.org/packages/Reeve.Adapters.Protocol) | 1.0.0 | grzonu | Wire protocol and crypto primitives shared between the Reeve backend and adapte… |
| 2026-11-28 12:43:04 | [OneGTMLab.LeadScoring](https://www.nuget.org/packages/OneGTMLab.LeadScoring) | 1.0.0 | OneGTMLab | Points-based lead scoring for B2B teams: write rules such as "title:contains:vp… |
| 2026-11-28 12:43:06 | [OneGTMLab.SalesVelocity](https://www.nuget.org/packages/OneGTMLab.SalesVelocity) | 1.0.0 | OneGTMLab | Sales velocity calculator for B2B teams: opportunities x win rate x average dea… |
| 2026-11-28 12:49:00 | [Npt.UiKit](https://www.nuget.org/packages/Npt.UiKit) | 0.1.0 | npt | Avalonia 12 共用 UI：语义色板（浅色/深色）、工具栏与输入框样式、窗口标题栏按钮、Growl 浮窗提示、剪贴板助手。 |
| 2026-11-28 13:10:13 | [CSharpCDT](https://www.nuget.org/packages/CSharpCDT) | 2.1.0 | Aidan Newsome | C# bindings for Artem Ogre's CDT, constrained Delaunay triangulation, as Python… |
| 2026-11-28 13:11:51 | [TerraFluent.Barcode.Mcp](https://www.nuget.org/packages/TerraFluent.Barcode.Mcp) | 1.3.0 | Saheb Ansari | A Model Context Protocol (MCP) server, installed as a .NET tool, that lets AI a… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
