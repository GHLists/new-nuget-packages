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

## Latest list — 2026-12-06 14:22 UTC

New packages created between 2026-12-06 13:21 UTC and 2026-12-06 14:22 UTC.

[Full CSV](data/new-nuget-packages-2026-12-06T14-22-22-49549Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-06 13:27:26 | [Zenvara.Sdk.Abstractions](https://www.nuget.org/packages/Zenvara.Sdk.Abstractions) | 3.0.0 | Zenvara | Zenvara Connector ABI — the frozen abstraction contract (Value / Payload / AppE… |
| 2026-12-06 13:27:27 | [Zenvara.Sdk.Schema](https://www.nuget.org/packages/Zenvara.Sdk.Schema) | 3.0.0 | Zenvara | Zenvara Connector Schema — Type Provider for the connector manifest (name.conne… |
| 2026-12-06 13:27:28 | [Zenvara.Sdk](https://www.nuget.org/packages/Zenvara.Sdk) | 3.0.0 | Zenvara | Zenvara Connector SDK — single reference for connector authoring. Provides Core… |
| 2026-12-06 13:27:28 | [Zenvara.Sdk.Services](https://www.nuget.org/packages/Zenvara.Sdk.Services) | 3.0.0 | Zenvara | Zenvara SDK — the UNFROZEN pack<->host service tier (first-party seams; not par… |
| 2026-12-06 13:27:29 | [Zenvara.Sdk.Runtime](https://www.nuget.org/packages/Zenvara.Sdk.Runtime) | 3.0.0 | Zenvara | Zenvara Connector SDK runtime companion — Newtonsoft-coupled helpers (Value/JTo… |
| 2026-12-06 13:27:30 | [Zenvara.Sdk.Testing](https://www.nuget.org/packages/Zenvara.Sdk.Testing) | 3.0.0 | Zenvara | Zenvara SDK — test helpers for connector authors (mock InvocationContext / logg… |
| 2026-12-06 13:27:46 | [Gantry.Transport.WinRm](https://www.nuget.org/packages/Gantry.Transport.WinRm) | 0.4.0 | Patrick Matthiesen | Authenticated HTTPS WinRM transport for Gantry Windows targets. |
| 2026-12-06 13:27:46 | [Gantry.Testing](https://www.nuget.org/packages/Gantry.Testing) | 0.4.0 | Patrick Matthiesen | Test Gantry pipelines against in-memory targets and secrets. |
| 2026-12-06 13:27:47 | [Gantry.Modules.Windows](https://www.nuget.org/packages/Gantry.Modules.Windows) | 0.4.0 | Patrick Matthiesen | Windows installer and feature reconciliation for Gantry. |
| 2026-12-06 13:27:49 | [Gantry.Secrets.CyberArk](https://www.nuget.org/packages/Gantry.Secrets.CyberArk) | 0.4.0 | Patrick Matthiesen | CyberArk Central Credential Provider integration for Gantry. |
| 2026-12-06 13:27:50 | [Gantry.Modules.Apt](https://www.nuget.org/packages/Gantry.Modules.Apt) | 0.4.0 | Patrick Matthiesen | Declarative APT package and repository management for Gantry. |
| 2026-12-06 13:40:06 | [mbse.Auriga.Extensions](https://www.nuget.org/packages/mbse.Auriga.Extensions) | 2.0.0 | Sam Gerene | Query extension methods for the Auriga Capella object model: architecture-layer… |
| 2026-12-06 13:40:06 | [mbse.Auriga.Reporting](https://www.nuget.org/packages/mbse.Auriga.Reporting) | 2.0.0 | Sam Gerene | Turns Eclipse Capella / Sirius diagrams into the artifacts a reader consumes: S… |
| 2026-12-06 13:40:14 | [mbse.Auriga.Tools](https://www.nuget.org/packages/mbse.Auriga.Tools) | 2.0.0 | Sam Gerene | A command line application that exports the diagrams of an Eclipse Capella mode… |
| 2026-12-06 13:40:18 | [mbse.Auriga.Xmi](https://www.nuget.org/packages/mbse.Auriga.Xmi) | 2.0.0 | Sam Gerene | XMI readers and writers for Eclipse Capella models: .capella / .melodymodeller… |
| 2026-12-06 14:06:11 | [Rocket.Surgery.ApiTracking.Tool](https://www.nuget.org/packages/Rocket.Surgery.ApiTracking.Tool) | 2026.12.0 | David Driscoll,Rocket Surgeon… | Creates, fills and ships the PublicAPI/InternalAPI.*.txt and AnalyzerReleases.*… |
| 2026-12-06 14:06:12 | [Rocket.Surgery.ApiTracking](https://www.nuget.org/packages/Rocket.Surgery.ApiTracking) | 2026.12.0 | David Driscoll,Rocket Surgeon… | Keeps the PublicAPI/InternalAPI.*.txt files of Microsoft.CodeAnalysis.PublicApi… |
| 2026-12-06 14:09:00 | [Digihaven.Library.FeatureGate.Testing](https://www.nuget.org/packages/Digihaven.Library.FeatureGate.Testing) | 1.0.0 | Digihaven | Test double for Digihaven.Library.FeatureGate: an in-memory IFeatureGate set up… |
| 2026-12-06 14:09:00 | [Digihaven.Library.FeatureGate](https://www.nuget.org/packages/Digihaven.Library.FeatureGate) | 1.0.0 | Digihaven | Feature gates declared in appsettings: booleans, random percentages, weighted r… |
| 2026-12-06 14:09:01 | [Digihaven.Library.FeatureGate.AspNetCore](https://www.nuget.org/packages/Digihaven.Library.FeatureGate.AspNetCore) | 1.0.0 | Digihaven | ASP.NET Core integration for Digihaven.Library.FeatureGate: [FeatureGate("Name"… |
| 2026-12-06 14:10:36 | [JimoMaps.Client](https://www.nuget.org/packages/JimoMaps.Client) | 1.0.0 | Jimo Kenya Limited | Free .NET API client for Jimo Maps: API-key access, public map data, and option… |
| 2026-12-06 14:11:25 | [JimoMaps.Blazor](https://www.nuget.org/packages/JimoMaps.Blazor) | 1.0.0 | Jimo Kenya Limited | Jimo KE Maps Blazor component with points, map styles and optional navigation.… |
| 2026-12-06 14:11:55 | [JimoMaps.Maui](https://www.nuget.org/packages/JimoMaps.Maui) | 1.0.0 | Jimo Kenya Limited | Jimo Maps MAUI WebView control with map points and optional navigation. |
| 2026-12-06 14:13:28 | [Phydelta.Ph4Blazor](https://www.nuget.org/packages/Phydelta.Ph4Blazor) | 1.0.0 | Phydelta LTD | Native Blazor components (layout, navigation, forms, tables, overlays) with the… |
| 2026-12-06 14:13:32 | [Phydelta.Ph4Blazor.Icons](https://www.nuget.org/packages/Phydelta.Ph4Blazor.Icons) | 1.0.0 | Phydelta LTD | Icon component for Blazor without JavaScript: Feather (inline SVG), Font Awesom… |
| 2026-12-06 14:13:34 | [Phydelta.Ph4Blazor.Charts](https://www.nuget.org/packages/Phydelta.Ph4Blazor.Charts) | 1.0.0 | Phydelta LTD | Charts for Ph4Blazor with Apache ECharts 6 (JS interop): EChart component with… |
| 2026-12-06 14:13:35 | [Phydelta.Ph4Blazor.Themes.Bootstrap](https://www.nuget.org/packages/Phydelta.Ph4Blazor.Themes.Bootstrap) | 1.0.0 | Phydelta LTD | Unmodified Bootstrap 5.3 theme for Ph4Blazor, with a compatibility layer for th… |
| 2026-12-06 14:13:37 | [Phydelta.Ph4Blazor.Integrations.Calendar](https://www.nuget.org/packages/Phydelta.Ph4Blazor.Integrations.Calendar) | 1.0.0 | Phydelta LTD | Optional Ph4Blazor integration with FullCalendar 6 (MIT): event calendar with m… |
| 2026-12-06 14:13:38 | [Phydelta.Ph4Blazor.Integrations.CodeEditor](https://www.nuget.org/packages/Phydelta.Ph4Blazor.Integrations.CodeEditor) | 1.0.0 | Phydelta LTD | Optional Ph4Blazor integration with CodeMirror 6: plain-text editor with syntax… |
| 2026-12-06 14:13:41 | [Phydelta.Ph4Blazor.Integrations.Maps](https://www.nuget.org/packages/Phydelta.Ph4Blazor.Integrations.Maps) | 1.0.0 | Phydelta LTD | Optional Ph4Blazor integration with Leaflet: maps with tile layers, markers wit… |
| 2026-12-06 14:15:04 | [C-Sharp-V.AdptCore-Debug](https://www.nuget.org/packages/C-Sharp-V.AdptCore-Debug) | 7.0.1 | David Le Bansais | Core Library of the C#V Assembly Documentation Parser Tool. |
| 2026-12-06 14:15:06 | [C-Sharp-V.AdptCore](https://www.nuget.org/packages/C-Sharp-V.AdptCore) | 7.0.1 | David Le Bansais | Core Library of the C#V Assembly Documentation Parser Tool. |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
