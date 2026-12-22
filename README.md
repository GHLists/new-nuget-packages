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

## Latest list — 2026-12-22 07:22 UTC

New packages created between 2026-12-22 06:20 UTC and 2026-12-22 07:22 UTC.

[Full CSV](data/new-nuget-packages-2026-12-22T07-22-08-428045Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-22 06:31:39 | [HamsterWheel.HLinq.EntityFrameworkCore](https://www.nuget.org/packages/HamsterWheel.HLinq.EntityFrameworkCore) | 0.16.0 | HamsterWheel.HLinq.EntityFram… | enables EF specific optimizations in HLinq |
| 2026-12-22 06:44:00 | [OuraPayment](https://www.nuget.org/packages/OuraPayment) | 0.1.0 | OuraPayment | .NET SDK for OuraPayment: take eSewa, Khalti and Fonepay payments in Nepal. |
| 2026-12-22 06:48:36 | [ZkTeco.Net](https://www.nuget.org/packages/ZkTeco.Net) | 1.0.0 | ZkTeco.Net contributors | Async .NET client for the ZKTeco standalone terminal TCP protocol. |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
