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

## Latest list — 2026-12-12 20:19 UTC

New packages created between 2026-12-12 19:22 UTC and 2026-12-12 20:19 UTC.

[Full CSV](data/new-nuget-packages-2026-12-12T20-19-06-268469Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-12 19:22:56 | [DevAM.SpiceSharpGenerator](https://www.nuget.org/packages/DevAM.SpiceSharpGenerator) | 3.2.3-fixed | Sven Boulanger | A source generator that is built to help extending the functionality of the Spi… |
| 2026-12-12 19:24:41 | [FluentCMS.Components](https://www.nuget.org/packages/FluentCMS.Components) | 1.0.0 | FluentCMS | An opinionated, minimal Blazor component library: native HTML, one stylesheet,… |
| 2026-12-12 19:27:43 | [Socordia.Sdk](https://www.nuget.org/packages/Socordia.Sdk) | 0.2.0 | Furesoft, Socordia-Org | MSBuild SDK for Socordia |
| 2026-12-12 19:36:30 | [EByte.Splicer.AspNetCore](https://www.nuget.org/packages/EByte.Splicer.AspNetCore) | 0.2.0 | EByte | ASP.NET Core integration for Splicer: plug-ins add MVC controllers that appear… |
| 2026-12-12 19:36:33 | [Nextorm.Extensions.Airflow.MySql](https://www.nuget.org/packages/Nextorm.Extensions.Airflow.MySql) | 1.0.0 | Nextorm.Extensions.Airflow.My… | Nextorm repository context for the Apache Airflow 3.4.0 MySQL schema. |
| 2026-12-12 19:36:35 | [Nextorm.Extensions.Airflow.PostgreSql](https://www.nuget.org/packages/Nextorm.Extensions.Airflow.PostgreSql) | 1.1.0 | Nextorm.Extensions.Airflow.Po… | Nextorm repository context for the Apache Airflow 3.4.0 PostgreSQL schema. |
| 2026-12-12 19:36:36 | [Nextorm.Extensions.Airflow.Sqlite](https://www.nuget.org/packages/Nextorm.Extensions.Airflow.Sqlite) | 1.0.0 | Nextorm.Extensions.Airflow.Sq… | Nextorm repository context for the Apache Airflow 3.4.0 SQLite schema. |
| 2026-12-12 19:40:48 | [AurorisNet.Umbraco.CultureFallback](https://www.nuget.org/packages/AurorisNet.Umbraco.CultureFallback) | 18.4.0.1 | Auroris | Uses Umbraco language fallback settings for published routes, navigation and pr… |
| 2026-12-12 19:44:52 | [ApimLocal.Aspire.Hosting](https://www.nuget.org/packages/ApimLocal.Aspire.Hosting) | 1.2.0 | Josh Garverick | Runs the apim-local Azure API Management gateway in an Aspire AppHost, on your… |
| 2026-12-12 19:46:15 | [Tedd.SQLite3.PCLRaw](https://www.nuget.org/packages/Tedd.SQLite3.PCLRaw) | 0.2.32-preview | Tedd | Managed SQLitePCLRaw provider for the Tedd.SQLite3 engine, Microsoft.Data.Sqlit… |
| 2026-12-12 19:46:44 | [AdaskoTheBeAsT.ClamAV.Client](https://www.nuget.org/packages/AdaskoTheBeAsT.ClamAV.Client) | 1.0.0 | AdaskoTheBeAsT | High-performance, security-hardened .NET client for ClamAV clamd supporting TCP… |
| 2026-12-12 19:59:34 | [Mauve.Governance.Build](https://www.nuget.org/packages/Mauve.Governance.Build) | 0.21.0 | mauve | Reusable MSBuild asset that derives PackageReleaseNotes from the current change… |
| 2026-12-12 20:01:09 | [QDay.OpenTelemetry](https://www.nuget.org/packages/QDay.OpenTelemetry) | 0.1.3 | Sean McDonald | Adds the telemetry of the QDay post-quantum readiness scanner to an OpenTelemet… |
| 2026-12-12 20:01:09 | [QDay.Reporting](https://www.nuget.org/packages/QDay.Reporting) | 0.1.3 | Sean McDonald | Writes the result of a QDay post-quantum readiness scan as CycloneDX CBOM, SARI… |
| 2026-12-12 20:01:10 | [QDay.Azure](https://www.nuget.org/packages/QDay.Azure) | 0.1.3 | Sean McDonald | Finds the certificates and keys in Azure Key Vault that a quantum computer will… |
| 2026-12-12 20:01:10 | [QDay.Core](https://www.nuget.org/packages/QDay.Core) | 0.1.3 | Sean McDonald | The model, the algorithm catalog and the scoring of QDay, a scanner that finds… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
