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

## Latest list — 2026-12-21 08:19 UTC

New packages created between 2026-12-21 07:22 UTC and 2026-12-21 08:19 UTC.

[Full CSV](data/new-nuget-packages-2026-12-21T08-19-00-103164Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-21 07:28:17 | [Zpc.SOA.Client](https://www.nuget.org/packages/Zpc.SOA.Client) | 1.0.0 | Zpc.SOA.Client | Package Description |
| 2026-12-21 07:38:10 | [PCox.Sqlite](https://www.nuget.org/packages/PCox.Sqlite) | 0.1.1 | Peter Cox | Online SQLite snapshots with validated, atomic publication. |
| 2026-12-21 07:45:29 | [ZapLib.SqlServer](https://www.nuget.org/packages/ZapLib.SqlServer) | 3.0.0-beta1 | Zap Lin | SQL Server data access module for ZapLib v3 (.NET 8), powered by Microsoft.Data… |
| 2026-12-21 07:45:31 | [ZapLib.Oracle](https://www.nuget.org/packages/ZapLib.Oracle) | 3.0.0-beta1 | Zap Lin | Oracle database access module for ZapLib v3 (.NET 8), powered by Oracle.Managed… |
| 2026-12-21 07:45:33 | [ZapLib.Mail](https://www.nuget.org/packages/ZapLib.Mail) | 3.0.0-beta1 | Zap Lin | SMTP mail module for ZapLib v3 (.NET 8), powered by MailKit. Supports STARTTLS,… |
| 2026-12-21 07:45:35 | [ZapLib.AspNetCore](https://www.nuget.org/packages/ZapLib.AspNetCore) | 3.0.0-beta1 | Zap Lin | ASP.NET Core integration module for ZapLib v3 (.NET 8). Provides [ValidPlatform… |
| 2026-12-21 07:49:26 | [Dhanman.Shared.Contracts.Geography](https://www.nuget.org/packages/Dhanman.Shared.Contracts.Geography) | 1.0.0 | Dhanman.Shared.Contracts.Geog… | Package Description |
| 2026-12-21 07:50:39 | [SudachiSharp](https://www.nuget.org/packages/SudachiSharp) | 0.1.0 | SudachiSharp contributors | Unofficial pure C# port of the Sudachi Japanese morphological analyzer (V1 dict… |
| 2026-12-21 08:11:20 | [Gyscence.Tools.Logging](https://www.nuget.org/packages/Gyscence.Tools.Logging) | 1.0.0 | Gyscence | The logging contracts of Gyscence apps: ILogManager, which a logger plugin (e.g… |
| 2026-12-21 08:11:39 | [Gyscence.Tools.Logging.NLog](https://www.nuget.org/packages/Gyscence.Tools.Logging.NLog) | 1.0.0 | Gyscence | NLog logger plugin for Gyscence.Tools.Logging. Implements ILogManager with NLog… |
| 2026-12-21 08:11:49 | [Gyscence.Tools.Configuration](https://www.nuget.org/packages/Gyscence.Tools.Configuration) | 1.0.0 | Gyscence | The configuration files of Gyscence apps: system and user directories, System.j… |
| 2026-12-21 08:13:09 | [AwAUI.Android.App](https://www.nuget.org/packages/AwAUI.Android.App) | 0.3.0 | AwAUI | AwAUI Android application entry package: the AwAUI runtime, the Android platfor… |
| 2026-12-21 08:13:12 | [AwAUI.Browser.App](https://www.nuget.org/packages/AwAUI.Browser.App) | 0.3.0 | AwAUI | AwAUI browser application entry package: the AwAUI runtime, the WebAssembly pla… |
| 2026-12-21 08:13:24 | [AwAUI.Desktop.App](https://www.nuget.org/packages/AwAUI.Desktop.App) | 0.3.0 | AwAUI | AwAUI desktop application entry package: the AwAUI runtime plus the Windows, ma… |
| 2026-12-21 08:13:41 | [AwAUI.Hosting](https://www.nuget.org/packages/AwAUI.Hosting) | 0.3.0 | AwAUI | AwAUI platform-neutral application builder shared by the desktop, browser and m… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
