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

## Latest list — 2026-12-17 01:19 UTC

New packages created between 2026-12-17 00:22 UTC and 2026-12-17 01:19 UTC.

[Full CSV](data/new-nuget-packages-2026-12-17T01-19-18-86826Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-17 00:24:53 | [Quilt4Net.Toolkit.Live](https://www.nuget.org/packages/Quilt4Net.Toolkit.Live) | 1.0.34 | Thargelion AB | Live feature toggles and remote configuration for ASP.NET Core hosts: Quilt4Net… |
| 2026-12-17 00:28:53 | [Patina.Testing](https://www.nuget.org/packages/Patina.Testing) | 3.0.0 | Tom Laird-McConnell | Test helpers for Patina: AllocationAssert.None(warmUp, measured) fails when cod… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
