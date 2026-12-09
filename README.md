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

## Latest list — 2026-12-09 04:21 UTC

New packages created between 2026-12-09 03:21 UTC and 2026-12-09 04:21 UTC.

[Full CSV](data/new-nuget-packages-2026-12-09T04-21-07-016611Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-09 03:31:11 | [Lindera](https://www.nuget.org/packages/Lindera) | 7.4.0 | Minoru Osuka | .NET binding for Lindera, a morphological analysis engine for CJK text, over it… |
| 2026-12-09 03:59:01 | [AtomUI.Tools.Agent.Knowledge](https://www.nuget.org/packages/AtomUI.Tools.Agent.Knowledge) | 1.0.0 | Qinware Technologies Ltd. | AtomUI Agent knowledge models for manifests, product bundles and Token snapshot… |
| 2026-12-09 03:59:02 | [AtomUI.Tools.Agent.Docs](https://www.nuget.org/packages/AtomUI.Tools.Agent.Docs) | 1.0.0 | Qinware Technologies Ltd. | Tool that extracts AtomUI Agent knowledge from product projects configured by a… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
