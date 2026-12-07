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

## Latest list — 2026-12-07 21:18 UTC

New packages created between 2026-12-07 20:22 UTC and 2026-12-07 21:18 UTC.

[Full CSV](data/new-nuget-packages-2026-12-07T21-18-57-790823Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-07 20:30:11 | [NetEvolve.Ids](https://www.nuget.org/packages/NetEvolve.Ids) | 0.41.0 | NetEvolve, samtrion | Source generator for strongly typed IDs with zero overhead compared to the raw… |
| 2026-12-07 20:35:48 | [Copaster.Folders.LocalTools](https://www.nuget.org/packages/Copaster.Folders.LocalTools) | 2026.112.107.2-loca… | Copaster.Folders.LocalTools | Package Description |
| 2026-12-07 20:41:30 | [En16931Sharp](https://www.nuget.org/packages/En16931Sharp) | 0.1.0 | Kyle Hinton | Native, zero-Java, offline .NET 8+ library for parsing and validating EN 16931… |
| 2026-12-07 20:41:44 | [Jpcl](https://www.nuget.org/packages/Jpcl) | 2.2.0 | Clove Twilight | Read and write JPCL configuration files. |
| 2026-12-07 20:41:46 | [Jpcl.Cli](https://www.nuget.org/packages/Jpcl.Cli) | 2.2.0 | Clove Twilight | Command-line tools for checking, formatting, and converting JPCL configuration… |
| 2026-12-07 20:47:26 | [IKVM17](https://www.nuget.org/packages/IKVM17) | 8.16.0 | Erik Repo,Jerome Haltom,Shad… | Java SE 17 Virtual Machine for .NET |
| 2026-12-07 20:48:09 | [Vulthil.Extensions.Retention](https://www.nuget.org/packages/Vulthil.Extensions.Retention) | 2.0.0 | Vulthil | Retention sweep for Vulthil — one hosted service that periodically deletes a st… |
| 2026-12-07 20:52:59 | [Microsoft.Agents.AI.A2A](https://www.nuget.org/packages/Microsoft.Agents.AI.A2A) | 1.29.0-rc1 | Microsoft | Provides Microsoft Agent Framework support for Agent2Agent (A2A) protocol. |
| 2026-12-07 21:00:35 | [Elsa.ReactStudio.Dashboard](https://www.nuget.org/packages/Elsa.ReactStudio.Dashboard) | 3.11.0 | Elsa Workflows Community | Elsa React Studio Preview. Opt-in; the Blazor Studio remains the default. |
| 2026-12-07 21:00:36 | [Elsa.ReactStudio.Host](https://www.nuget.org/packages/Elsa.ReactStudio.Host) | 3.11.0 | Elsa Workflows Community | Elsa React Studio Preview. Opt-in; the Blazor Studio remains the default. |
| 2026-12-07 21:00:36 | [Elsa.ReactStudio.Secrets](https://www.nuget.org/packages/Elsa.ReactStudio.Secrets) | 3.11.0 | Elsa Workflows Community | Elsa React Studio Preview. Opt-in; the Blazor Studio remains the default. |
| 2026-12-07 21:00:38 | [Elsa.ReactStudio.UserTasks](https://www.nuget.org/packages/Elsa.ReactStudio.UserTasks) | 3.11.0 | Elsa Workflows Community | Elsa React Studio Preview. Opt-in; the Blazor Studio remains the default. |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
