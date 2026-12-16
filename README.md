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

## Latest list — 2026-12-16 16:19 UTC

New packages created between 2026-12-16 15:19 UTC and 2026-12-16 16:19 UTC.

[Full CSV](data/new-nuget-packages-2026-12-16T16-19-07-769175Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-16 15:26:41 | [Salable.SDK](https://www.nuget.org/packages/Salable.SDK) | 1.0.0 | Salable | Official .NET SDK for the Salable API. |
| 2026-12-16 15:31:02 | [ElbaniqueLabs.Mcp.OAuthProxy](https://www.nuget.org/packages/ElbaniqueLabs.Mcp.OAuthProxy) | 1.0.0 | ElbaniqueLabs | Stdio proxy for Streamable HTTP MCP servers using OAuth 2.0 client credentials. |
| 2026-12-16 15:36:23 | [Eva.Api](https://www.nuget.org/packages/Eva.Api) | 0.4.0 | EVA-Software | API of the EVA platform for plugins. |
| 2026-12-16 15:36:24 | [Eva.Sdk](https://www.nuget.org/packages/Eva.Sdk) | 0.4.0 | EVA-Software | MSBuild SDK for EVA plugins: one configuration per Revit version. |
| 2026-12-16 15:45:54 | [Vercuski.Factory.Mcp](https://www.nuget.org/packages/Vercuski.Factory.Mcp) | 1.1.0 | Scott Vercuski | A Model Context Protocol (MCP) server for the Vercuski Software Factory: lists… |
| 2026-12-16 15:51:47 | [Luna.Avalonia](https://www.nuget.org/packages/Luna.Avalonia) | 0.2.1 | Acanixz | A Windows XP "Luna" visual theme for Avalonia UI, ported from XP.css. |
| 2026-12-16 16:05:18 | [ExponentialCMS.Client](https://www.nuget.org/packages/ExponentialCMS.Client) | 0.0.1 | 7x (se7enx.com) | The .NET client of the Exponential content REST API (/api/content/v1), generate… |
| 2026-12-16 16:08:25 | [Ten99.D365.PluginRegistration](https://www.nuget.org/packages/Ten99.D365.PluginRegistration) | 1.0.0 | 1099 Ventures | Attributes that declare Dataverse plugin steps and images on the plugin class.… |
| 2026-12-16 16:08:28 | [Ten99.D365.PluginRegistration.Tool](https://www.nuget.org/packages/Ten99.D365.PluginRegistration.Tool) | 1.0.0 | 1099 Ventures | Registers Dataverse plugin steps and images declared with Ten99.D365.PluginRegi… |
| 2026-12-16 16:08:30 | [SuccessMortgagePartners.TrustEngine.Client](https://www.nuget.org/packages/SuccessMortgagePartners.TrustEngine.Client) | 0.1.0 | Success Mortgage Partners | A .NET client for the Trust Engine (formerly Sales Boomerang) API: leads (list… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
