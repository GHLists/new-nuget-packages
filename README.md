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

## Latest list — 2026-12-15 02:20 UTC

New packages created between 2026-12-15 01:20 UTC and 2026-12-15 02:20 UTC.

[Full CSV](data/new-nuget-packages-2026-12-15T02-20-00-222199Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-15 01:29:02 | [Vercuski.BuildingBlocks.AspNetCore](https://www.nuget.org/packages/Vercuski.BuildingBlocks.AspNetCore) | 0.1.0 | Scott Vercuski | Correlation IDs, application version reporting and JSON health check responses… |
| 2026-12-15 01:29:28 | [Vercuski.BuildingBlocks.Data](https://www.nuget.org/packages/Vercuski.BuildingBlocks.Data) | 0.1.0 | Scott Vercuski | Separate read and write database connections for CQRS applications, on any ADO.… |
| 2026-12-15 01:29:49 | [Vercuski.BuildingBlocks.Data.MySql](https://www.nuget.org/packages/Vercuski.BuildingBlocks.Data.MySql) | 0.1.0 | Scott Vercuski | MySQL and MariaDB provider for Vercuski.BuildingBlocks.Data. |
| 2026-12-15 01:30:09 | [Vercuski.BuildingBlocks.Data.PostgreSql](https://www.nuget.org/packages/Vercuski.BuildingBlocks.Data.PostgreSql) | 0.1.0 | Scott Vercuski | PostgreSQL provider for Vercuski.BuildingBlocks.Data. |
| 2026-12-15 01:30:29 | [Vercuski.BuildingBlocks.Data.SqlServer](https://www.nuget.org/packages/Vercuski.BuildingBlocks.Data.SqlServer) | 0.1.0 | Scott Vercuski | SQL Server provider for Vercuski.BuildingBlocks.Data. |
| 2026-12-15 01:30:45 | [Vercuski.BuildingBlocks.Domain](https://www.nuget.org/packages/Vercuski.BuildingBlocks.Domain) | 0.1.0 | Scott Vercuski | Base types for domain entities. No dependencies. |
| 2026-12-15 01:38:16 | [Core.AspNet.Web.Entity](https://www.nuget.org/packages/Core.AspNet.Web.Entity) | 1.0.0.26348 | Piero Viano | System.Web.Entity on .NET 10 - the EntityDataSource control, running on Entity… |
| 2026-12-15 01:42:01 | [Extension.AdoDb](https://www.nuget.org/packages/Extension.AdoDb) | 1.0.0.26349 | Extension.AdoDb | Dapper-style extension methods for the ADODB Connection of Standard.AdoDb: GetS… |
| 2026-12-15 01:44:27 | [Net4x.PackageConfigToPackageReference](https://www.nuget.org/packages/Net4x.PackageConfigToPackageReference) | 1.0.0.26348 | PackageConfigToPackageReferen… | Package Description |
| 2026-12-15 01:46:43 | [XLibur.DocumentFormat.OpenXml.Framework](https://www.nuget.org/packages/XLibur.DocumentFormat.OpenXml.Framework) | 3.5.100 | XLibur | The Open XML SDK provides tools for working with Office Word, Excel, and PowerP… |
| 2026-12-15 01:46:44 | [XLibur.DocumentFormat.OpenXml](https://www.nuget.org/packages/XLibur.DocumentFormat.OpenXml) | 3.5.100 | XLibur | The Open XML SDK provides tools for working with Office Word, Excel, and PowerP… |
| 2026-12-15 01:46:46 | [XLibur.DocumentFormat.OpenXml.Linq](https://www.nuget.org/packages/XLibur.DocumentFormat.OpenXml.Linq) | 3.5.100 | XLibur | Provides additional LINQ functionality to the Open XML SDK to allow operations… |
| 2026-12-15 01:46:46 | [XLibur.DocumentFormat.OpenXml.Features](https://www.nuget.org/packages/XLibur.DocumentFormat.OpenXml.Features) | 3.5.100 | XLibur | Provides additional functionality to the Open XML SDK. |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
