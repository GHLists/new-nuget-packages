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

## Latest list — 2026-12-10 00:19 UTC

New packages created between 2026-12-09 23:18 UTC and 2026-12-10 00:19 UTC.

[Full CSV](data/new-nuget-packages-2026-12-10T00-19-29-049209Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-09 23:31:07 | [Laniakea](https://www.nuget.org/packages/Laniakea) | 1.0.1 | Laniakea UI contributors | An ImGui overlay menu for .NET on Windows: write a settings class, get a themed… |
| 2026-12-09 23:31:08 | [Laniakea.Bridge](https://www.nuget.org/packages/Laniakea.Bridge) | 1.0.1 | Laniakea UI contributors | The game side of a Laniakea UI menu: read the menu's settings, run its buttons,… |
| 2026-12-09 23:31:09 | [Laniakea.Templates](https://www.nuget.org/packages/Laniakea.Templates) | 1.0.1 | Laniakea UI contributors | dotnet new laniakea: a working Laniakea UI overlay menu with one page and one p… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
