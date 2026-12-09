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

## Latest list — 2026-12-09 02:19 UTC

New packages created between 2026-12-09 01:20 UTC and 2026-12-09 02:19 UTC.

[Full CSV](data/new-nuget-packages-2026-12-09T02-19-23-82929Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-09 01:36:52 | [CSharpModelsToTypeScript](https://www.nuget.org/packages/CSharpModelsToTypeScript) | 2.0.2 | CSharpModelsToTypeScript | A .NET tool that generates TypeScript interfaces and enums from your C# models,… |
| 2026-12-09 01:46:56 | [Reignite.BuildStamp](https://www.nuget.org/packages/Reignite.BuildStamp) | 1.0.0 | Reignite Software Performance | Writes reignite-build.json (repository, branch, commit, build) into your build… |
| 2026-12-09 01:48:22 | [Reignite.Optimizely.Counters.ConfiguredCommerce](https://www.nuget.org/packages/Reignite.Optimizely.Counters.ConfiguredCommerce) | 1.0.0 | Reignite Software Performance | Performance counters for Optimizely Configured Commerce: cache, repository and… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
