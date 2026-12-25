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

## Latest list — 2026-12-25 08:19 UTC

New packages created between 2026-12-25 07:21 UTC and 2026-12-25 08:19 UTC.

[Full CSV](data/new-nuget-packages-2026-12-25T08-19-14-073391Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-25 07:36:14 | [Azunt.Components.Mvc](https://www.nuget.org/packages/Azunt.Components.Mvc) | 1.0.0 | Azunt | Accessible MVC and Razor Pages pager Tag Helper with four standalone styles. |
| 2026-12-25 07:36:51 | [Azunt.Components.Paging](https://www.nuget.org/packages/Azunt.Components.Paging) | 1.0.0 | Azunt | Page ranges and button windows for Azunt pagers. |
| 2026-12-25 07:38:17 | [Sunda.NET](https://www.nuget.org/packages/Sunda.NET) | 0.1.0 | aldirafa | Sundanese for .NET: convert between Latin and Sundanese script (aksara Sunda),… |
| 2026-12-25 07:41:30 | [ZL.DataDistribution](https://www.nuget.org/packages/ZL.DataDistribution) | 1.1.0 | dingyuw | ZL.DataDistribution 通用数据传输分发类库（netstandard2.0 / net48 / net10.0）：多通道队列、状态与自检、可扩… |
| 2026-12-25 07:52:04 | [OJDSDK](https://www.nuget.org/packages/OJDSDK) | 0.1.0 | OpenJoystickDriver contributo… | Client for the OpenJoystickDriver SDK endpoint: controllers, profiles, mods, ou… |
| 2026-12-25 07:53:02 | [Kalvato.Core](https://www.nuget.org/packages/Kalvato.Core) | 0.1.0 | Mohsen Vaziri | The Kalvato engine, independent of the web framework and the database. |
| 2026-12-25 07:53:03 | [Kalvato.Cli](https://www.nuget.org/packages/Kalvato.Cli) | 0.1.0 | Mohsen Vaziri | Opens an admin panel on any PostgreSQL or SQL Server database, and turns it int… |
| 2026-12-25 07:53:04 | [Kalvato.Sql](https://www.nuget.org/packages/Kalvato.Sql) | 0.1.0 | Mohsen Vaziri | Dapper and raw SQL provider for Kalvato. |
| 2026-12-25 07:53:04 | [Kalvato.Testing](https://www.nuget.org/packages/Kalvato.Testing) | 0.1.0 | Mohsen Vaziri | Tests the lists, forms, actions and rules of a Kalvato panel without a browser,… |
| 2026-12-25 07:53:05 | [Kalvato.Mcp](https://www.nuget.org/packages/Kalvato.Mcp) | 0.1.0 | Mohsen Vaziri | Lets agents work with a Kalvato panel through the Model Context Protocol, with… |
| 2026-12-25 07:53:06 | [Kalvato.EntityFrameworkCore](https://www.nuget.org/packages/Kalvato.EntityFrameworkCore) | 0.1.0 | Mohsen Vaziri | Entity Framework Core provider for Kalvato. |
| 2026-12-25 07:53:06 | [Kalvato.Ask](https://www.nuget.org/packages/Kalvato.Ask) | 0.1.0 | Mohsen Vaziri | Lets people ask a Kalvato panel questions in plain language, with the language… |
| 2026-12-25 07:53:07 | [Kalvato.AspNetCore](https://www.nuget.org/packages/Kalvato.AspNetCore) | 0.1.0 | Mohsen Vaziri | The Kalvato panel for ASP.NET Core, with its user interface embedded. |
| 2026-12-25 07:53:07 | [Kalvato.Identity](https://www.nuget.org/packages/Kalvato.Identity) | 0.1.0 | Mohsen Vaziri | Sign-in pages for Kalvato panels on ASP.NET Core Identity, with two-step sign-i… |
| 2026-12-25 07:53:08 | [Kalvato](https://www.nuget.org/packages/Kalvato) | 0.1.0 | Mohsen Vaziri | Admin panel and business-app framework for ASP.NET Core. Installs the panel, th… |
| 2026-12-25 08:04:29 | [Shz.BackgroundJobs.RabbitMQ](https://www.nuget.org/packages/Shz.BackgroundJobs.RabbitMQ) | 0.3.0 | Shizaki | Announces enqueued background jobs over RabbitMQ so workers start them at once. |
| 2026-12-25 08:04:45 | [Shz.MultiTenancy.AspNetCore](https://www.nuget.org/packages/Shz.MultiTenancy.AspNetCore) | 0.3.0 | Shizaki | HTTP tenant resolution: claim, query, header, subdomain and cookie contributors… |
| 2026-12-25 08:12:05 | [SJ.Excel](https://www.nuget.org/packages/SJ.Excel) | 26.12.25.1 | SJ.Excel | Package Description |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
