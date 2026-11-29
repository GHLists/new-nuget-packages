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

## Latest list — 2026-11-29 22:20 UTC

New packages created between 2026-11-29 21:19 UTC and 2026-11-29 22:20 UTC.

[Full CSV](data/new-nuget-packages-2026-11-29T22-20-04-091079Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-11-29 21:31:07 | [OrmSight](https://www.nuget.org/packages/OrmSight) | 0.0.1-alpha | Reda | N+1 query detection for EF Core, EF6 and NHibernate. Coming soon at https://orm… |
| 2026-11-29 22:03:04 | [Limbo.Umbraco.Tasks](https://www.nuget.org/packages/Limbo.Umbraco.Tasks) | 17.0.0-alpha001 | Anders Bjerner | Small Umbraco package for helping running tasks. |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
