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

## Latest list — 2026-12-01 14:21 UTC

New packages created between 2026-12-01 13:19 UTC and 2026-12-01 14:21 UTC.

[Full CSV](data/new-nuget-packages-2026-12-01T14-21-16-592899Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-01 13:26:24 | [nmdbx](https://www.nuget.org/packages/nmdbx) | 0.15.0.2 | Anatoly Zhmur | .NET bindings for libmdbx, a fast, compact, embedded transactional key-value da… |
| 2026-12-01 13:32:51 | [AITS.XReport](https://www.nuget.org/packages/AITS.XReport) | 0.1.0-preview | AITS | XReport - AITS internal .NET reporting engine (PDF, Excel, CSV, HTML). |
| 2026-12-01 13:33:26 | [AITS.XReport.Viewer](https://www.nuget.org/packages/AITS.XReport.Viewer) | 0.1.0-preview | AITS | XReport - AITS internal .NET reporting engine (PDF, Excel, CSV, HTML). |
| 2026-12-01 13:39:00 | [Naravel.Templates](https://www.nuget.org/packages/Naravel.Templates) | 0.3.0 | Naravel contributors | dotnet new templates for Naravel: a ready application with a Laravel-like folde… |
| 2026-12-01 13:46:09 | [Bitwarden.Server.Sdk.Http](https://www.nuget.org/packages/Bitwarden.Server.Sdk.Http) | 0.1.0 | Bitwarden Inc. | Outbound HTTP for Bitwarden services: SSRF protection and trust of an internal… |
| 2026-12-01 13:51:38 | [Heroku.AppLink](https://www.nuget.org/packages/Heroku.AppLink) | 0.1.0 | Heroku | Heroku AppLink SDK: parse invocations from Salesforce and look up Heroku AppLin… |
| 2026-12-01 13:55:26 | [VeloLinq](https://www.nuget.org/packages/VeloLinq) | 0.1.0 | Maksim MsiGrib | High-performance, low-allocation LINQ to Objects library for .NET 11 built on v… |
| 2026-12-01 14:01:13 | [Umbraco.Community.Automate.GitHub](https://www.nuget.org/packages/Umbraco.Community.Automate.GitHub) | 18.0.0 | Pascal Meyer | Automate actions for GitHub: dispatch workflows, create issues and comments, an… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
