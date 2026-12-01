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

## Latest list — 2026-12-01 17:20 UTC

New packages created between 2026-12-01 16:19 UTC and 2026-12-01 17:20 UTC.

[Full CSV](data/new-nuget-packages-2026-12-01T17-20-51-424116Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-01 16:27:20 | [Tooark.Media.Video](https://www.nuget.org/packages/Tooark.Media.Video) | 5.0.0 | Paulo Sergio de Freitas Junior | Library that turns one uploaded video into streaming renditions by calling the… |
| 2026-12-01 16:27:29 | [Tooark.Mediator.Caching](https://www.nuget.org/packages/Tooark.Mediator.Caching) | 5.0.0 | Paulo Sergio de Freitas Junior | Library that caches Tooark.Mediator queries with Tooark.Caching and removes the… |
| 2026-12-01 16:27:56 | [TLS](https://www.nuget.org/packages/TLS) | 0.6.0 | HMBSbige | Fully managed TLS and DTLS for .NET |
| 2026-12-01 16:30:51 | [Tooark.Caching.Distributed](https://www.nuget.org/packages/Tooark.Caching.Distributed) | 5.0.0 | Paulo Sergio de Freitas Junior | Library that adds the distributed level to Tooark.Caching over one connection s… |
| 2026-12-01 16:31:38 | [Tooark.Caching](https://www.nuget.org/packages/Tooark.Caching) | 5.0.0 | Paulo Sergio de Freitas Junior | Library for application caching in .NET projects: get-or-set with stampede prot… |
| 2026-12-01 16:31:42 | [Tooark.Media.Image](https://www.nuget.org/packages/Tooark.Media.Image) | 5.0.0 | Paulo Sergio de Freitas Junior | Library that turns one uploaded image into resized variants with Magick.NET: HE… |
| 2026-12-01 16:40:01 | [ArchitectureGuardrails](https://www.nuget.org/packages/ArchitectureGuardrails) | 0.1.0 | jmfloreszazo | Small BCL-only reflection helpers, MSBuild project discovery and a configurable… |
| 2026-12-01 16:49:22 | [AWSSDK.Context](https://www.nuget.org/packages/AWSSDK.Context) | 4.1.0 | Amazon Web Services | The Amazon Web Services SDK for .NET - AWS Context |
| 2026-12-01 16:50:44 | [AWSSDK.Assurance](https://www.nuget.org/packages/AWSSDK.Assurance) | 4.1.0 | Amazon Web Services | The Amazon Web Services SDK for .NET - AWS Assurance |
| 2026-12-01 16:52:38 | [NewLife.Imaging.Native](https://www.nuget.org/packages/NewLife.Imaging.Native) | 1.0.2026.1202 | 新生命开发团队 | Third-party native codec adapters for NewLife.Imaging: libjpeg-turbo, libpng, l… |
| 2026-12-01 16:55:46 | [Hirondelle](https://www.nuget.org/packages/Hirondelle) | 0.4.0 | JB Wautier | Light migration tool for SQLite: runs embedded SQL scripts in order, one transa… |
| 2026-12-01 16:57:13 | [DotNetDiag.HealthChecks.Milvus](https://www.nuget.org/packages/DotNetDiag.HealthChecks.Milvus) | 11.0.4 | Xabaril Contributors | HealthChecks.Milvus is the health check package for Milvus. |
| 2026-12-01 17:03:55 | [OracleSqlParser.Fluent](https://www.nuget.org/packages/OracleSqlParser.Fluent) | 1.0.0 | aklein53 | Fluent builders that create and edit OracleSqlParser syntax trees (SELECT, INSE… |
| 2026-12-01 17:05:07 | [SQLScriptDOM.Fluent](https://www.nuget.org/packages/SQLScriptDOM.Fluent) | 1.0.0 | aklein53 | Fluent builders that create and edit Microsoft ScriptDom T-SQL syntax trees (SE… |
| 2026-12-01 17:05:44 | [NewLife.Vision](https://www.nuget.org/packages/NewLife.Vision) | 1.0.2026.1202 | 新生命开发团队 | Turn pixels into structured results such as text, barcodes, objects and faces,… |
| 2026-12-01 17:07:51 | [Aiursoft.EmployeeCenter.Client](https://www.nuget.org/packages/Aiursoft.EmployeeCenter.Client) | 10.0.0 | empl | Access Aiursoft EmployeeCenter APIs from the command line using a personal API… |
| 2026-12-01 17:08:05 | [Aiursoft.EmployeeCenter.SDK](https://www.nuget.org/packages/Aiursoft.EmployeeCenter.SDK) | 10.0.0 | Aiursoft.EmployeeCenter.SDK | Access EmployeeCenter APIs using a personal API key. |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
