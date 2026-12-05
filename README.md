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

## Latest list — 2026-12-05 05:20 UTC

New packages created between 2026-12-05 04:20 UTC and 2026-12-05 05:20 UTC.

[Full CSV](data/new-nuget-packages-2026-12-05T05-20-24-078333Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-05 04:29:42 | [HandSupportLib.ImageProcessing](https://www.nuget.org/packages/HandSupportLib.ImageProcessing) | 2.0.3 | Mohammed Alsailamy | Image card builder on SkiaSharp: high quality Arabic text, rotation, SVG masks,… |
| 2026-12-05 04:48:59 | [Meadowlark.Foundation.Build](https://www.nuget.org/packages/Meadowlark.Foundation.Build) | 0.3.0 | Meadowlark Software | Shared build settings, analyzer severities and banned APIs for Meadowlark .NET… |
| 2026-12-05 04:59:27 | [Meadowlark.Foundation.Platform](https://www.nuget.org/packages/Meadowlark.Foundation.Platform) | 0.1.0 | Meadowlark Software | Injectable file system and environment seams, so code never reads files or envi… |
| 2026-12-05 04:59:40 | [Meadowlark.Foundation.Hosting](https://www.nuget.org/packages/Meadowlark.Foundation.Hosting) | 0.1.0 | Meadowlark Software | Background work for a generic host: scheduled jobs with a status board, work th… |
| 2026-12-05 05:00:03 | [Meadowlark.Foundation.Web](https://www.nuget.org/packages/Meadowlark.Foundation.Web) | 0.1.0 | Meadowlark Software | What every web API that serves its own client shares: forwarded headers from li… |
| 2026-12-05 05:00:07 | [Meadowlark.Foundation.ServiceDefaults](https://www.nuget.org/packages/Meadowlark.Foundation.ServiceDefaults) | 0.1.0 | Meadowlark Software | What every service shares: OpenTelemetry logs, metrics and traces, service disc… |
| 2026-12-05 05:00:20 | [Meadowlark.Foundation.Persistence.Postgres.Testing](https://www.nuget.org/packages/Meadowlark.Foundation.Persistence.Postgres.Testing) | 0.1.0 | Meadowlark Software | A real Postgres for tests, in a container started once per run, with an empty d… |
| 2026-12-05 05:00:25 | [Meadowlark.Foundation.Web.Testing](https://www.nuget.org/packages/Meadowlark.Foundation.Web.Testing) | 0.1.0 | Meadowlark Software | A web site on a loopback port of its own, for tests of a service's pipeline ove… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
