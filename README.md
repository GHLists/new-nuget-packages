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

## Latest list — 2026-12-27 20:21 UTC

New packages created between 2026-12-27 19:21 UTC and 2026-12-27 20:21 UTC.

[Full CSV](data/new-nuget-packages-2026-12-27T20-21-38-936217Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-27 19:25:54 | [ArvionTech.DataverseRetestPlanner](https://www.nuget.org/packages/ArvionTech.DataverseRetestPlanner) | 0.3.2.1 | ArvionTech | Compare published Dataverse table metadata in XrmToolBox and export a regressio… |
| 2026-12-27 19:29:51 | [MintPlayer.MP3](https://www.nuget.org/packages/MintPlayer.MP3) | 11.0.0 | MintPlayer | Writes MP3 files (MPEG-1 Layer III) from samples, in managed code without depen… |
| 2026-12-27 19:29:55 | [RuleLoom.EntityFrameworkCore](https://www.nuget.org/packages/RuleLoom.EntityFrameworkCore) | 0.10.0 | Stefan Totev | Keeps the RuleLoom catalog in your application's PostgreSQL database with EF Co… |
| 2026-12-27 19:32:25 | [PatternGuard.Analyzer](https://www.nuget.org/packages/PatternGuard.Analyzer) | 0.1.2552.34643 | Amerilytics | Checks C# member order, naming, code metrics and architecture rules in every bu… |
| 2026-12-27 19:32:34 | [PatternGuard.Cli.Render](https://www.nuget.org/packages/PatternGuard.Cli.Render) | 0.1.2552.34643 | Amerilytics | Draws PatternGuard's call diagrams as PNG images. An add-on for the PatternGuar… |
| 2026-12-27 19:32:35 | [PatternGuard.Cli](https://www.nuget.org/packages/PatternGuard.Cli) | 0.1.2552.34643 | Amerilytics | PatternGuard's command line. Puts C# files in your team's layout, checks them i… |
| 2026-12-27 19:32:41 | [EyePop.Sdk](https://www.nuget.org/packages/EyePop.Sdk) | 5.0.0 | EyePop | .NET client for the EyePop pipeline API. Pre-release. |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
