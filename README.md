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

## Latest list — 2026-12-21 02:19 UTC

New packages created between 2026-12-21 01:21 UTC and 2026-12-21 02:19 UTC.

[Full CSV](data/new-nuget-packages-2026-12-21T02-19-00-098446Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-21 01:54:56 | [Semanticus.Dax](https://www.nuget.org/packages/Semanticus.Dax) | 1.1.2 | Kane Snyder | Standalone, zero-dependency MIT C# DAX lexer and full-fidelity lossless red/gre… |
| 2026-12-21 02:07:02 | [ValIO.Generators.GDScript](https://www.nuget.org/packages/ValIO.Generators.GDScript) | 0.1.4 | ValIO Contributors | Godot 4 GDScript models and HTTPRequest clients generated from ValIO IR. |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
