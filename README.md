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

## Latest list — 2026-11-28 19:19 UTC

New packages created between 2026-11-28 18:22 UTC and 2026-11-28 19:19 UTC.

[Full CSV](data/new-nuget-packages-2026-11-28T19-19-34-458671Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-11-28 18:40:02 | [Phares.View.by.Distance.Rename](https://www.nuget.org/packages/Phares.View.by.Distance.Rename) | 11.0.100.450 | Mike Phares | Package Description |
| 2026-11-28 19:12:49 | [NCode.Coordination.PostgreSql](https://www.nuget.org/packages/NCode.Coordination.PostgreSql) | 0.14.0 | NCode Group | The PostgreSQL provider of NCode.Coordination: coordination over PostgreSQL 15… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
