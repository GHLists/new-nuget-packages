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

## Latest list — 2026-12-01 06:21 UTC

New packages created between 2026-12-01 05:21 UTC and 2026-12-01 06:21 UTC.

[Full CSV](data/new-nuget-packages-2026-12-01T06-21-13-626704Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-01 05:42:26 | [Rechunk.Storage.SqlServer](https://www.nuget.org/packages/Rechunk.Storage.SqlServer) | 0.4.0 | Challa Ravindranath | SQL Server and Azure SQL storage for Rechunk fingerprints, revisions, audit, de… |
| 2026-12-01 05:46:56 | [Smspva.Sdk](https://www.nuget.org/packages/Smspva.Sdk) | 0.1.0 | SMSPVA | Official C# and .NET SDK for SMSPVA SMS activation, phone number rental and pri… |
| 2026-12-01 05:52:10 | [SoftwareFirst.Stoa.Templates](https://www.nuget.org/packages/SoftwareFirst.Stoa.Templates) | 0.1.0 | Software First | dotnet new stoa: Domain, Application, Infrastructure and Api projects, Aspire w… |
| 2026-12-01 05:56:16 | [NiceShell.Shims.Cli](https://www.nuget.org/packages/NiceShell.Shims.Cli) | 2026.112.101.2 | NiceShell.Shims.Cli | Package Description |
| 2026-12-01 06:00:00 | [NiceShell.Shims](https://www.nuget.org/packages/NiceShell.Shims) | 2026.112.101.2 | NiceShell.Shims | Package Description |
| 2026-12-01 06:06:10 | [QuantiveCorp.Infrastructure.Common](https://www.nuget.org/packages/QuantiveCorp.Infrastructure.Common) | 1.0.0 | KatanaSGC | Shared .NET 10 infrastructure building blocks for QuantiveCorp services: Postgr… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
