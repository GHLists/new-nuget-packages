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

## Latest list — 2026-12-29 07:20 UTC

New packages created between 2026-12-29 06:19 UTC and 2026-12-29 07:20 UTC.

[Full CSV](data/new-nuget-packages-2026-12-29T07-20-17-926388Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-29 06:23:39 | [CrossTML](https://www.nuget.org/packages/CrossTML) | 1.0.0 | CrossTML | Provides shared functionality to tModLoader mods that wouldn't fit into tML. No… |
| 2026-12-29 06:41:36 | [AlibabaCloud.SDK.Health20261215](https://www.nuget.org/packages/AlibabaCloud.SDK.Health20261215) | 1.0.0 | Alibaba Cloud | Alibaba Cloud Health (20261215) SDK Library for .NET |
| 2026-12-29 06:56:59 | [Gt.IoTelemetry.CNC.Kede](https://www.nuget.org/packages/Gt.IoTelemetry.CNC.Kede) | 1.0.5 | Gt.IoTelemetry.CNC.Kede | Package Description |
| 2026-12-29 06:57:00 | [Gt.IoTelemetry.CNC.Simulator](https://www.nuget.org/packages/Gt.IoTelemetry.CNC.Simulator) | 1.0.5 | Gt.IoTelemetry.CNC.Simulator | Package Description |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
