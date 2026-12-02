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

## Latest list — 2026-12-02 06:21 UTC

New packages created between 2026-12-02 05:19 UTC and 2026-12-02 06:21 UTC.

[Full CSV](data/new-nuget-packages-2026-12-02T06-21-55-58218Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-02 05:25:42 | [NepaliPanchanga](https://www.nuget.org/packages/NepaliPanchanga) | 1.0.0 | Mahesh Kumar Yadav | Offline Bikram Sambat (BS) ↔ Gregorian (AD) date converter (1901–2199 BS) and a… |
| 2026-12-02 05:26:27 | [AspNet.Core.Dispatcher](https://www.nuget.org/packages/AspNet.Core.Dispatcher) | 1.1.0 | Nahid | In-process messaging for .NET: send a request to a single handler, publish a no… |
| 2026-12-02 05:36:20 | [HyperPdfLibrary.Render.Managed](https://www.nuget.org/packages/HyperPdfLibrary.Render.Managed) | 4.7.0 | Glenn Watson and Contributors | Managed drawing services for HyperPdfLibrary: a CPU rasteriser with no native d… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
