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

## Latest list — 2026-11-29 06:19 UTC

New packages created between 2026-11-29 05:20 UTC and 2026-11-29 06:19 UTC.

[Full CSV](data/new-nuget-packages-2026-11-29T06-19-30-034139Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-11-29 05:49:12 | [Isam.Data.EntityFrameworkCore](https://www.nuget.org/packages/Isam.Data.EntityFrameworkCore) | 1.0.0.26333 | pieroviano | The Entity Framework Core provider for Isam.Data.IsamClient: maps a DbContext o… |
| 2026-11-29 05:50:55 | [Paradox.Data.EntityFrameworkCore](https://www.nuget.org/packages/Paradox.Data.EntityFrameworkCore) | 1.0.0.26333 | pieroviano | The Entity Framework Core provider for Paradox.Data.ParadoxClient: maps a DbCon… |
| 2026-11-29 05:58:39 | [Frameset.Web](https://www.nuget.org/packages/Frameset.Web) | 1.3.1 | robinhoodjim | .Net Framework Web Package including WebMvc fundmental and Models. |
| 2026-11-29 06:08:23 | [Celly.Json](https://www.nuget.org/packages/Celly.Json) | 0.1.0 | Brad Westness | High-performance, minimal-allocation System.Text.Json adapter, JSON Schema stat… |
| 2026-11-29 06:12:36 | [OneGTMLab.SeatUtilization](https://www.nuget.org/packages/OneGTMLab.SeatUtilization) | 1.0.0 | OneGTMLab | Seat utilization from a CSV of seats paid, seats active and your own price per… |
| 2026-11-29 06:12:38 | [OneGTMLab.TieredCommission](https://www.nuget.org/packages/OneGTMLab.TieredCommission) | 1.0.0 | OneGTMLab | Tiered commission payout from a CSV of closed amount and quota per rep, using o… |
| 2026-11-29 06:13:18 | [Fantasy-Next.Server](https://www.nuget.org/packages/Fantasy-Next.Server) | 1.0.0 | qq362946 | Fantasy-Next 服务器框架。 |
| 2026-11-29 06:13:44 | [Fantasy-Next.DotNet](https://www.nuget.org/packages/Fantasy-Next.DotNet) | 1.0.0 | qq362946 | Fantasy-Next .NET 客户端。 |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
