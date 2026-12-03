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

## Latest list — 2026-12-03 11:19 UTC

New packages created between 2026-12-03 10:21 UTC and 2026-12-03 11:19 UTC.

[Full CSV](data/new-nuget-packages-2026-12-03T11-19-26-426161Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-03 10:21:13 | [Sunmeat.Portal](https://www.nuget.org/packages/Sunmeat.Portal) | 1.0.0 | Олександр Загоруйко | Any file. Any storage. One gateway. File management, streaming, synchronization… |
| 2026-12-03 10:25:59 | [Pycom.Settings](https://www.nuget.org/packages/Pycom.Settings) | 0.1.1-alpha | Pycom | Domain-agnostic, multi-tenant dynamic system settings SDK for Pycom hosts: stro… |
| 2026-12-03 10:26:02 | [Pycom.Settings.AspNetCore](https://www.nuget.org/packages/Pycom.Settings.AspNetCore) | 0.1.1-alpha | Pycom | Optional ASP.NET Core Minimal API endpoints (MapPycomSettingsEndpoints) and Dat… |
| 2026-12-03 10:32:03 | [Plugin.Maui.AdvancedPullToRefresh](https://www.nuget.org/packages/Plugin.Maui.AdvancedPullToRefresh) | 1.0.0 | Michele Nucci | Pull-to-refresh for .NET MAUI CollectionView with an indicator of your own: a r… |
| 2026-12-03 10:52:28 | [rna.Notifications](https://www.nuget.org/packages/rna.Notifications) | 0.10.11 | rna | rna notification services: configurable HTTP SMS gateway client and SMTP email… |
| 2026-12-03 10:54:52 | [HtmlForgeX.Design](https://www.nuget.org/packages/HtmlForgeX.Design) | 3.0.0 | Przemyslaw Klys | The theme, design tokens, design packs, icon catalog and value types HtmlForgeX… |
| 2026-12-03 10:55:52 | [HtmlForgeX.Hosting](https://www.nuget.org/packages/HtmlForgeX.Hosting) | 3.0.0 | Przemyslaw Klys | Serves HtmlForgeX apps from any web host: pages per request, action handlers, p… |
| 2026-12-03 10:56:10 | [HtmlForgeX.HttpListener](https://www.nuget.org/packages/HtmlForgeX.HttpListener) | 3.0.0 | Przemyslaw Klys | Serves HtmlForgeX apps from System.Net.HttpListener. |
| 2026-12-03 10:56:17 | [HtmlForgeX.Operations](https://www.nuget.org/packages/HtmlForgeX.Operations) | 3.0.0 | Przemyslaw Klys | Operations blocks shared by HtmlForgeX products: findings and overall health wi… |
| 2026-12-03 11:01:36 | [Kuestenlogik.Bowire.Topology](https://www.nuget.org/packages/Kuestenlogik.Bowire.Topology) | 2.13.0 | Kuestenlogik | Bowire UI extension — a topology view: the nodes of a cluster, a broker or a se… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
