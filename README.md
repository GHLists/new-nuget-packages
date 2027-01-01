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

## Latest list — 2027-01-01 04:20 UTC

New packages created between 2027-01-01 03:21 UTC and 2027-01-01 04:20 UTC.

[Full CSV](data/new-nuget-packages-2027-01-01T04-20-22-06906Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2027-01-01 03:35:39 | [FluentCertificates.Loader](https://www.nuget.org/packages/FluentCertificates.Loader) | 0.29.0 | Michael Monsour | FluentCertificates.Loader is part of the FluentCertificates package. This libra… |
| 2027-01-01 03:47:38 | [Drawing.Maui](https://www.nuget.org/packages/Drawing.Maui) | 1.0.0 | Craig Griffiths | A .NET MAUI drawing editor with vector strokes, shapes, text and JSON persisten… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
