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

## Latest list — 2026-12-13 17:18 UTC

New packages created between 2026-12-13 16:21 UTC and 2026-12-13 17:18 UTC.

[Full CSV](data/new-nuget-packages-2026-12-13T17-18-54-058596Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-13 16:23:16 | [AppLogger.Gromova2026](https://www.nuget.org/packages/AppLogger.Gromova2026) | 1.0.0 | Veronika Gromova | Simple logger library for lab work 5 |
| 2026-12-13 16:23:34 | [KeelMatrix.DnsReadiness](https://www.nuget.org/packages/KeelMatrix.DnsReadiness) | 0.1.0 | KeelMatrix | Check whether expected DNS-01 TXT values are visible at every discovered author… |
| 2026-12-13 16:25:33 | [Saraff.DjVu.Tiff](https://www.nuget.org/packages/Saraff.DjVu.Tiff) | 0.2.0 | SARAFF SOFTWARE | TIFF to DjVu and DjVu to TIFF conversion bridge. |
| 2026-12-13 16:35:05 | [GeWuYou.GFramework.Networking.Steam](https://www.nuget.org/packages/GeWuYou.GFramework.Networking.Steam) | 2.6.0 | GFramework.Networking.Steam | Engine-independent Steamworks peer transport, lobby platform, native library re… |
| 2026-12-13 16:40:05 | [Wivaryn.Cli](https://www.nuget.org/packages/Wivaryn.Cli) | 0.1.0-preview2 | Wivaryn | Project-local command-line tools for developing, building, and publishing Wivar… |
| 2026-12-13 16:49:47 | [Dwekat.Praytime](https://www.nuget.org/packages/Dwekat.Praytime) | 0.1.0 | Praytime | Offline Islamic prayer time calculation with 24 methods and IANA time zones. |
| 2026-12-13 16:55:49 | [LogicArray.Pulse9](https://www.nuget.org/packages/LogicArray.Pulse9) | 1.0.0 | LogicArray | Client for the Pulse9 Control API, webhook events and app control. |
| 2026-12-13 16:58:51 | [OIU.Libs.Data.InMemory](https://www.nuget.org/packages/OIU.Libs.Data.InMemory) | 3.5.0.69 | Lester Pastrana | Package Description |
| 2026-12-13 17:07:45 | [KeelMatrix.ParquetPrune](https://www.nuget.org/packages/KeelMatrix.ParquetPrune) | 0.1.0 | KeelMatrix | Create a standalone Parquet file containing selected columns by copying their c… |
| 2026-12-13 17:08:45 | [SwastikCodes.Docs](https://www.nuget.org/packages/SwastikCodes.Docs) | 0.3.2 | Shwastik Tech Solutions Pvt L… | API documentation and a request collection for ASP.NET Core, read from your min… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
