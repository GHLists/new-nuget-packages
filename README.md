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

## Latest list — 2026-12-23 13:20 UTC

New packages created between 2026-12-23 12:20 UTC and 2026-12-23 13:20 UTC.

[Full CSV](data/new-nuget-packages-2026-12-23T13-20-07-084072Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-23 12:21:47 | [IssueWorktree](https://www.nuget.org/packages/IssueWorktree) | 0.1.0 | usikpavel | Git worktrees for issue tasks: start, sync, merge, accept, close, status. |
| 2026-12-23 12:32:02 | [gAPI.Templates](https://www.nuget.org/packages/gAPI.Templates) | 0.1.1-beta | Willem Beltman | Scaffold a complete gAPI solution. |
| 2026-12-23 12:33:38 | [NetIntelligentChat.Contracts](https://www.nuget.org/packages/NetIntelligentChat.Contracts) | 0.2.0 | mahach666 | Give the tools of your plug-in to the NetIntelligentChat chat that runs in the… |
| 2026-12-23 12:34:14 | [Chrononuensis.Periods](https://www.nuget.org/packages/Chrononuensis.Periods) | 0.38.0 | Cédric L. Charlier | Lightweight, dependency-free calendar and instant period values, relations, set… |
| 2026-12-23 12:39:39 | [Keel.ModLoader](https://www.nuget.org/packages/Keel.ModLoader) | 0.9.1 | Ratte | Build Sea Power mods for Keel without copying DLLs around: Anchor Chain's libra… |
| 2026-12-23 12:46:36 | [Soenneker.SecApi.HttpClients](https://www.nuget.org/packages/Soenneker.SecApi.HttpClients) | 11.0.2 | Jake Soenneker | A thread-safe singleton HttpClient for SecApi's OpenAPI integration. |
| 2026-12-23 12:48:25 | [TYoshimura.IntervalArithmetic](https://www.nuget.org/packages/TYoshimura.IntervalArithmetic) | 1.0.0 | T.Yoshimura | Interval arithmetic with double-double bounds and linear algebra with interval-… |
| 2026-12-23 12:50:55 | [Soenneker.SecApi.OpenApiClient](https://www.nuget.org/packages/Soenneker.SecApi.OpenApiClient) | 11.0.1 | Jake Soenneker | A generated OpenAPI client for SEC-API.io EDGAR data. |
| 2026-12-23 12:51:52 | [Haval.MyToolkit](https://www.nuget.org/packages/Haval.MyToolkit) | 2.1.4 | Haval | Opinionated MAUI base layer for new apps — ViewModels, navigation, popups, cont… |
| 2026-12-23 12:56:37 | [Soenneker.SecApi.OpenApiClientUtil](https://www.nuget.org/packages/Soenneker.SecApi.OpenApiClientUtil) | 11.0.2 | Jake Soenneker | A thread-safe utility for obtaining SecApi's OpenApiClient singleton. |
| 2026-12-23 13:03:56 | [GitSync](https://www.nuget.org/packages/GitSync) | 2.0.0 | https://github.com/SimonCropp… | A tool to help synchronizing specific files and folders across GitHub hosted re… |
| 2026-12-23 13:05:37 | [Dynasties](https://www.nuget.org/packages/Dynasties) | 0.1.0 | Kingcean Tuan | Package Description |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
