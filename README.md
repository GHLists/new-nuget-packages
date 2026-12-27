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

## Latest list — 2026-12-27 02:22 UTC

New packages created between 2026-12-27 01:19 UTC and 2026-12-27 02:22 UTC.

[Full CSV](data/new-nuget-packages-2026-12-27T02-22-26-236063Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-27 01:24:19 | [XYS.Message.DB](https://www.nuget.org/packages/XYS.Message.DB) | 3.1.0 | Zhng | Package Description |
| 2026-12-27 01:24:21 | [XYS.Message.Sms](https://www.nuget.org/packages/XYS.Message.Sms) | 3.1.0 | Zhng | Package Description |
| 2026-12-27 01:24:23 | [XYS.Message.Mail](https://www.nuget.org/packages/XYS.Message.Mail) | 3.1.0 | Zhng | Package Description |
| 2026-12-27 01:34:21 | [XYS.Message.Sms.Util](https://www.nuget.org/packages/XYS.Message.Sms.Util) | 3.0.0 | Zhng | Package Description |
| 2026-12-27 02:00:59 | [EricksonLopez.ValueObjects.Testing](https://www.nuget.org/packages/EricksonLopez.ValueObjects.Testing) | 3.0.0 | Erickson Lopez | FsCheck property-based Arbitrary generators and deterministic shrinkers for Eri… |
| 2026-12-27 02:05:22 | [MASS4.Timeline](https://www.nuget.org/packages/MASS4.Timeline) | 1.0.0 | Bruno Massa | Precise, domain-neutral timeline documents, typed animation and reversible edit… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
