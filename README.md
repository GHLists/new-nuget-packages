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

## Latest list — 2026-12-25 05:22 UTC

New packages created between 2026-12-25 04:19 UTC and 2026-12-25 05:22 UTC.

[Full CSV](data/new-nuget-packages-2026-12-25T05-22-44-925728Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-25 04:36:42 | [Goo.Themes](https://www.nuget.org/packages/Goo.Themes) | 0.1.0 | obselate | Drop-in cascading themes and bundled fonts for Goo across .NET languages. |
| 2026-12-25 04:44:28 | [WASU.Abstraction.MCP](https://www.nuget.org/packages/WASU.Abstraction.MCP) | 26.1225.12 | WASU.Abstraction.MCP | Package Description |
| 2026-12-25 04:51:52 | [MG.GitHubAutoUpdater](https://www.nuget.org/packages/MG.GitHubAutoUpdater) | 1.0.0 | Mauro Gutierrez | Lightweight, zero-dependency .NET auto-updater library for applications distrib… |
| 2026-12-25 04:54:57 | [WASU.Plugin.MTO](https://www.nuget.org/packages/WASU.Plugin.MTO) | 26.1225.12 | WASU.Plugin.MTO | Package Description |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
