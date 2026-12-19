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

## Latest list — 2026-12-19 03:21 UTC

New packages created between 2026-12-19 02:23 UTC and 2026-12-19 03:21 UTC.

[Full CSV](data/new-nuget-packages-2026-12-19T03-21-26-989885Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-19 02:47:26 | [FastIOCS](https://www.nuget.org/packages/FastIOCS) | 0.1.0 | anthony-sv | Short, fast input and output for competitive programming in C#. |
| 2026-12-19 02:50:01 | [Ovoni.Common](https://www.nuget.org/packages/Ovoni.Common) | 1.0.1 | tiouo | Shared mod entry point, logging and localization source for Oxygen Not Included… |
| 2026-12-19 02:50:03 | [Ovoni.Options](https://www.nuget.org/packages/Ovoni.Options) | 1.0.1 | tiouo | JSON settings and main menu options UI source for Oxygen Not Included mods. |
| 2026-12-19 03:01:12 | [AspireWorkspace.Core](https://www.nuget.org/packages/AspireWorkspace.Core) | 2026.11219.10258 | Ismail Hassani | Shared contract of AspireWorkspace: the local endpoint directory, workspace set… |
| 2026-12-19 03:01:13 | [AspireWorkspace.Hosting](https://www.nuget.org/packages/AspireWorkspace.Hosting) | 2026.11219.10258 | Ismail Hassani | Aspire AppHost extensions that publish a resource's dynamic endpoints to the As… |
| 2026-12-19 03:01:14 | [AspireWorkspace.Tool](https://www.nuget.org/packages/AspireWorkspace.Tool) | 2026.11219.10258 | Ismail Hassani | The aspire-workspace dotnet tool: a per-machine YARP gateway that serves every… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
