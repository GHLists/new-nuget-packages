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

## Latest list — 2026-12-10 12:19 UTC

New packages created between 2026-12-10 11:20 UTC and 2026-12-10 12:19 UTC.

[Full CSV](data/new-nuget-packages-2026-12-10T12-19-48-929902Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-10 11:37:02 | [ElasticEmail.Inbox](https://www.nuget.org/packages/ElasticEmail.Inbox) | 1.0.0 | Elastic Email | Official C# / .NET SDK for the Elastic Email Inbox API: read and send conversat… |
| 2026-12-10 11:53:56 | [Fluens.Migrations.PostgreSql.Runner](https://www.nuget.org/packages/Fluens.Migrations.PostgreSql.Runner) | 0.9.7 | P2P2 | PostgreSQL migration runner for Fluens: validated options and a FluentMigrator-… |
| 2026-12-10 11:54:02 | [Fluens.Web.DataProtection](https://www.nuget.org/packages/Fluens.Web.DataProtection) | 0.9.7 | P2P2 | ASP.NET Core Data Protection key ring persisted to a Fluens-owned table through… |
| 2026-12-10 12:06:01 | [BlazorTelemetryClient](https://www.nuget.org/packages/BlazorTelemetryClient) | 3.0.15 | Appliman | Preconfigured and extensible OpenTelemetry instrumentation for ASP.NET Core and… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
