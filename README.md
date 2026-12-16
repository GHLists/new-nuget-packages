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

## Latest list — 2026-12-16 18:21 UTC

New packages created between 2026-12-16 17:22 UTC and 2026-12-16 18:21 UTC.

[Full CSV](data/new-nuget-packages-2026-12-16T18-21-08-862349Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-16 17:24:10 | [HotSearch](https://www.nuget.org/packages/HotSearch) | 0.1.0 | Lumbridge | Turns plain English into FHIR search queries, such as "patients named Smith bor… |
| 2026-12-16 17:24:11 | [HotSearch.Cli](https://www.nuget.org/packages/HotSearch.Cli) | 0.1.0 | Lumbridge | The hotsearch command: turns plain English into FHIR search queries, and explai… |
| 2026-12-16 17:41:09 | [LCTCS.Shared.BannerGeoData](https://www.nuget.org/packages/LCTCS.Shared.BannerGeoData) | 1.1.103 | LCTCS.Shared.BannerGeoData | Package Description |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
