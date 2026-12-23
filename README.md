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

## Latest list — 2026-12-23 14:19 UTC

New packages created between 2026-12-23 13:20 UTC and 2026-12-23 14:19 UTC.

[Full CSV](data/new-nuget-packages-2026-12-23T14-19-20-493107Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-23 13:25:28 | [SqlTools.QueryBreakdown.Redshift](https://www.nuget.org/packages/SqlTools.QueryBreakdown.Redshift) | 0.5.1 | Lambda Associates | Amazon Redshift specific implementations for SqlTools, built on SqlTools.Postgr… |
| 2026-12-23 13:27:35 | [KD.UI.Rice](https://www.nuget.org/packages/KD.UI.Rice) | 26.12.2 | k0zi | Frameless Avalonia window with a custom title bar and Linux distro inspired the… |
| 2026-12-23 13:29:10 | [AI.Assist](https://www.nuget.org/packages/AI.Assist) | 1.0.0-beta01 | AI.Assist | Compile-time code map for AI agents: signatures, spans, file cards and dependen… |
| 2026-12-23 13:29:12 | [AI.Assist.Abstractions](https://www.nuget.org/packages/AI.Assist.Abstractions) | 1.0.0-beta01 | AI.Assist.Abstractions | The contracts and DTOs of the code map of AI.Assist: entries, file cards, manif… |
| 2026-12-23 13:29:13 | [AI.Assist.Common](https://www.nuget.org/packages/AI.Assist.Common) | 1.0.0-beta01 | AI.Assist.Common | Implementation of the code map format of AI.Assist: NDJSON, hashing, paths, rol… |
| 2026-12-23 13:29:15 | [AI.Assist.Cli](https://www.nuget.org/packages/AI.Assist.Cli) | 1.0.0-beta01 | AI.Assist.Cli | Command line of AI.Assist: install the agent guidance, publish the code map sna… |
| 2026-12-23 13:42:25 | [CrmGuys.Dataverse.Plugins](https://www.nuget.org/packages/CrmGuys.Dataverse.Plugins) | 0.2.0 | crm-guys | Base classes and enums for Microsoft Dataverse plugins and custom APIs that dec… |
| 2026-12-23 13:47:46 | [BlueConic.Maui](https://www.nuget.org/packages/BlueConic.Maui) | 0.1.0 | BlueConic | BlueConic SDK for .NET MAUI. A thin bridge over the BlueConic Android and iOS S… |
| 2026-12-23 13:58:19 | [Soenneker.Fred.OpenApiClient](https://www.nuget.org/packages/Soenneker.Fred.OpenApiClient) | 11.0.1 | Jake Soenneker | A generated OpenAPI client for FRED API versions 1 and 2. |
| 2026-12-23 13:58:32 | [Soenneker.Fred.HttpClients](https://www.nuget.org/packages/Soenneker.Fred.HttpClients) | 11.0.1 | Jake Soenneker | A thread-safe singleton HttpClient for Fred's OpenAPI integration. |
| 2026-12-23 14:04:08 | [Soenneker.Fred.OpenApiClientUtil](https://www.nuget.org/packages/Soenneker.Fred.OpenApiClientUtil) | 11.0.1 | Jake Soenneker | A thread-safe utility for obtaining Fred's OpenApiClient singleton. |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
