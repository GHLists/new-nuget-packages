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

## Latest list — 2026-11-28 15:19 UTC

New packages created between 2026-11-28 14:21 UTC and 2026-11-28 15:19 UTC.

[Full CSV](data/new-nuget-packages-2026-11-28T15-19-19-052067Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-11-28 15:09:44 | [net3000.content.client](https://www.nuget.org/packages/net3000.content.client) | 1.0.1 | Net3000.ca | Typed client for the Content Management (cm) routes on api.net3000.ca. One meth… |
| 2026-11-28 15:10:09 | [ShambleLog.RCL](https://www.nuget.org/packages/ShambleLog.RCL) | 1.0.0 | Adam O'Neil | A log viewer UI made with Radzen Components used with ShambleLog |
| 2026-11-28 15:11:41 | [Narity.Reporter](https://www.nuget.org/packages/Narity.Reporter) | 0.33.1 | Yavor Shahpasov | Reads a Crystal Reports .rpt file directly, with no SAP runtime, and renders it… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
