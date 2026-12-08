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

## Latest list — 2026-12-08 05:19 UTC

New packages created between 2026-12-08 04:21 UTC and 2026-12-08 05:19 UTC.

[Full CSV](data/new-nuget-packages-2026-12-08T05-19-31-56029Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-08 04:23:24 | [AppWeaver.Security.Authentication.AzureADB2C](https://www.nuget.org/packages/AppWeaver.Security.Authentication.AzureADB2C) | 1.0.0 | Bytestrone | AppWeaver Security Authentication AzureADB2C Library in AppWeaver framework. |
| 2026-12-08 04:32:27 | [AppWeaver.Security.Authentication.EntraExternalID](https://www.nuget.org/packages/AppWeaver.Security.Authentication.EntraExternalID) | 1.0.0 | Team AppWeaver | AppWeaver Security Authentication provider for Microsoft Entra External ID (CIA… |
| 2026-12-08 04:37:57 | [AppWeaver.Security.Authentication.JwtBearer](https://www.nuget.org/packages/AppWeaver.Security.Authentication.JwtBearer) | 1.0.0 | Team AppWeaver | AppWeaver Security Authentication JWT Bearer provider for issuing and validatin… |
| 2026-12-08 04:41:21 | [AppWeaver.Security.Authorization](https://www.nuget.org/packages/AppWeaver.Security.Authorization) | 1.0.0 | Team AppWeaver | AppWeaver Security Authorization Library in AppWeaver framework. |
| 2026-12-08 04:43:08 | [AwAUI.Android](https://www.nuget.org/packages/AwAUI.Android) | 0.1.4 | AwAUI | AwAUI: a pure C# cross-platform UI engine with declarative .awaui components, C… |
| 2026-12-08 04:44:24 | [AwAUI.iOS](https://www.nuget.org/packages/AwAUI.iOS) | 0.1.4 | AwAUI | AwAUI: a pure C# cross-platform UI engine with declarative .awaui components, C… |
| 2026-12-08 04:46:40 | [Minimdev.VerticalSlice.Template](https://www.nuget.org/packages/Minimdev.VerticalSlice.Template) | 1.0.0 | MinimDev | Production-ready .NET 10 Web API starter template with Vertical Slice Architect… |
| 2026-12-08 04:49:10 | [AppWeaver.Security.Authorization.RBAC](https://www.nuget.org/packages/AppWeaver.Security.Authorization.RBAC) | 1.0.0 | Team AppWeaver | AppWeaver Security Authorization RBAC Library in AppWeaver framework. |
| 2026-12-08 04:50:04 | [UiAutomation.Windows](https://www.nuget.org/packages/UiAutomation.Windows) | 0.1.0 | UiAutomation contributors | Record, locate, inspect, and automate Windows UI elements using reusable UI nod… |
| 2026-12-08 04:53:23 | [AppWeaver.Security.Identity](https://www.nuget.org/packages/AppWeaver.Security.Identity) | 1.0.0 | Team AppWeaver | AppWeaver Security Identity Library in AppWeaver framework. |
| 2026-12-08 04:59:22 | [AppWeaver.Security.Identity.AzureADB2C](https://www.nuget.org/packages/AppWeaver.Security.Identity.AzureADB2C) | 1.0.0 | Team AppWeaver | AppWeaver Security Identity AzureADB2C Library in AppWeaver framework. |
| 2026-12-08 05:03:20 | [AppWeaver.Security.Identity.Custom](https://www.nuget.org/packages/AppWeaver.Security.Identity.Custom) | 1.0.0 | Team AppWeaver | AppWeaver Security Custom Identity Library in AppWeaver framework. |
| 2026-12-08 05:09:29 | [Pons.Tmdb](https://www.nuget.org/packages/Pons.Tmdb) | 1.0.0 | novama | Small, resilient client for The Movie Database (TMDB) API v3: search movies and… |
| 2026-12-08 05:09:59 | [Pons.Plex](https://www.nuget.org/packages/Pons.Plex) | 1.0.0 | novama | Small, resilient client for the Plex Media Server API: server identity, library… |
| 2026-12-08 05:10:14 | [Pons.OpenSubtitles](https://www.nuget.org/packages/Pons.OpenSubtitles) | 1.0.0 | novama | Client for the OpenSubtitles.com REST API: search and download subtitles, with… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
