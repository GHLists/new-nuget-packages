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

## Latest list — 2026-12-26 23:19 UTC

New packages created between 2026-12-26 22:20 UTC and 2026-12-26 23:19 UTC.

[Full CSV](data/new-nuget-packages-2026-12-26T23-19-58-57254Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-26 22:21:22 | [Beep.DAL.Mapper](https://www.nuget.org/packages/Beep.DAL.Mapper) | 1.0.9 | Beep | Package Description |
| 2026-12-26 22:21:30 | [Beep.DAL.Processor](https://www.nuget.org/packages/Beep.DAL.Processor) | 1.0.9 | Beep | Package Description |
| 2026-12-26 22:30:17 | [Gears.Core](https://www.nuget.org/packages/Gears.Core) | 0.2.0 | Jacob Dahlke | The Gears domain: the Gears database records and data sources for every support… |
| 2026-12-26 22:35:50 | [Inertia.Net.Pwa](https://www.nuget.org/packages/Inertia.Net.Pwa) | 1.15.0 | Inertia.Net contributors | Optional manifest, offline projections, sync and Web Push support for Inertia.N… |
| 2026-12-26 22:39:21 | [Hydronium.Emitters](https://www.nuget.org/packages/Hydronium.Emitters) | 1.0.1 | 1suite | Package Description |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
