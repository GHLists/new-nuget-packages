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

## Latest list — 2026-12-08 19:18 UTC

New packages created between 2026-12-08 18:20 UTC and 2026-12-08 19:18 UTC.

[Full CSV](data/new-nuget-packages-2026-12-08T19-18-50-129796Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-08 18:34:01 | [DotNotStandard.Validation.Csla](https://www.nuget.org/packages/DotNotStandard.Validation.Csla) | 10.2.0 | DotNotStandard | Validation for .NET Csla applications, including CharacterSet tests |
| 2026-12-08 18:39:05 | [StockSharp.Server.Sbe](https://www.nuget.org/packages/StockSharp.Server.Sbe) | 5.0.0 | StockSharp Platform LLC https… | Server.Sbe More info on web site https://stocksharp.com/store/ |
| 2026-12-08 18:51:26 | [Nextorm.Extensions.ClickHouse](https://www.nuget.org/packages/Nextorm.Extensions.ClickHouse) | 1.0.0 | Nextorm.Extensions.ClickHouse | Nextorm repository context for the ClickHouse system catalog (system.columns an… |
| 2026-12-08 18:51:38 | [Nextorm.Extensions.MariaDb](https://www.nuget.org/packages/Nextorm.Extensions.MariaDb) | 1.0.0 | Nextorm.Extensions.MariaDb | Nextorm repository context for the MariaDB system catalog (information_schema C… |
| 2026-12-08 18:51:41 | [Nextorm.Extensions.MySql](https://www.nuget.org/packages/Nextorm.Extensions.MySql) | 1.0.0 | Nextorm.Extensions.MySql | Nextorm repository context for the MySQL system catalog (information_schema COL… |
| 2026-12-08 18:51:50 | [Nextorm.Extensions.SqlServer](https://www.nuget.org/packages/Nextorm.Extensions.SqlServer) | 1.0.0 | Nextorm.Extensions.SqlServer | Nextorm repository context for the SQL Server system catalog (sys.objects, sys.… |
| 2026-12-08 18:51:51 | [Nextorm.Extensions.Sqlite](https://www.nuget.org/packages/Nextorm.Extensions.Sqlite) | 1.0.0 | Nextorm.Extensions.Sqlite | Nextorm repository context for the SQLite system catalog (sqlite_schema, pragma… |
| 2026-12-08 18:58:41 | [Flip-Flop_Plus](https://www.nuget.org/packages/Flip-Flop_Plus) | 2.0.3 | Fredrik Hagland | Flip Flop component with expanded functionality |
| 2026-12-08 18:59:18 | [SinkSharp.Sinks.NATS](https://www.nuget.org/packages/SinkSharp.Sinks.NATS) | 1.0.0 | SinkSharp | NATS sink for SinkSharp. Publishes log events as JSON to a NATS subject via the… |
| 2026-12-08 19:03:41 | [StockSharp.Studio.Runner.Core](https://www.nuget.org/packages/StockSharp.Studio.Runner.Core) | 5.0.0 | StockSharp Platform LLC https… | Studio.Runner.Core More info on web site https://stocksharp.com/store/ |
| 2026-12-08 19:05:09 | [ShiftSoftware.ShiftIdentity.Auth.Validation](https://www.nuget.org/packages/ShiftSoftware.ShiftIdentity.Auth.Validation) | 2026.12.8.1 | aza.asim,Shift Software,Nahro | Package Description |
| 2026-12-08 19:05:17 | [ShiftSoftware.ShiftIdentity.Auth](https://www.nuget.org/packages/ShiftSoftware.ShiftIdentity.Auth) | 2026.12.8.1 | aza.asim,Shift Software,Nahro | Package Description |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
