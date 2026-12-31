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

## Latest list — 2026-12-31 07:21 UTC

New packages created between 2026-12-31 06:22 UTC and 2026-12-31 07:21 UTC.

[Full CSV](data/new-nuget-packages-2026-12-31T07-21-29-136984Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-31 06:24:15 | [MeliBuilder.Redis](https://www.nuget.org/packages/MeliBuilder.Redis) | 1.2.6 | MercadoCommerce | Optional Redis rule loader for MeliBuilder. |
| 2026-12-31 06:25:22 | [AmbesaSql.Data](https://www.nuget.org/packages/AmbesaSql.Data) | 1.0.0 | Sergi Ortiz Gómez | The ADO.NET provider of AmbesaSQL®, the SQL database that returns complete obje… |
| 2026-12-31 06:41:06 | [AmbesaSql.Dapper](https://www.nuget.org/packages/AmbesaSql.Dapper) | 1.0.0 | Sergi Ortiz Gómez | Dapper support for AmbesaSQL®, the SQL database that returns complete objects a… |
| 2026-12-31 06:43:48 | [AwAUI.Markdown](https://www.nuget.org/packages/AwAUI.Markdown) | 0.4.2 | AwAUI | Theme-agnostic streaming Markdown engine for AwAUI (StreamMark core & self-draw… |
| 2026-12-31 06:43:49 | [AwAUI.Markdown.Mermaid](https://www.nuget.org/packages/AwAUI.Markdown.Mermaid) | 0.4.2 | AwAUI | Zero-dependency pure-C# Mermaid diagram engine (24 diagram types) for AwAUI.Mar… |
| 2026-12-31 06:46:49 | [Usa.Smart.ComponentModel.DataAnnotations.Japanese.AspNetCore](https://www.nuget.org/packages/Usa.Smart.ComponentModel.DataAnnotations.Japanese.AspNetCore) | 3.0.0 | machi_pon | Smart data annotations japanese ASP.NET Core MVC library |
| 2026-12-31 06:53:14 | [Auderz.Shared.Storage](https://www.nuget.org/packages/Auderz.Shared.Storage) | 1.2.9 | Alfred Obialo for Auderz Team | One contract for uploaded files, with the place they are kept chosen by configu… |
| 2026-12-31 06:53:18 | [Auderz.Shared.Storage.AzureBlob](https://www.nuget.org/packages/Auderz.Shared.Storage.AzureBlob) | 1.2.9 | Alfred Obialo for Auderz Team | Keeps the files of Auderz.Shared.Storage in an Azure Blob Storage container, si… |
| 2026-12-31 06:53:21 | [Auderz.Shared.Storage.S3](https://www.nuget.org/packages/Auderz.Shared.Storage.S3) | 1.2.9 | Alfred Obialo for Auderz Team | Keeps the files of Auderz.Shared.Storage in an Amazon S3 bucket, or in any stor… |
| 2026-12-31 06:58:30 | [nextorm.pginline](https://www.nuget.org/packages/nextorm.pginline) | 1.3.1 | Alexey Shirshov | Execute Nextorm PostgreSQL queries and native transactions on embedded PostgreS… |
| 2026-12-31 06:58:31 | [nextorm.postgres.sql](https://www.nuget.org/packages/nextorm.postgres.sql) | 1.3.1 | Alexey Shirshov | PostgreSQL SQL dialect for Nextorm, a zero-SQL ORM for .NET: supplies the Postg… |
| 2026-12-31 07:00:18 | [AmbesaSql.EntityFrameworkCore](https://www.nuget.org/packages/AmbesaSql.EntityFrameworkCore) | 1.0.0 | Sergi Ortiz Gómez | The Entity Framework Core provider of AmbesaSQL®, the SQL database that returns… |
| 2026-12-31 07:00:37 | [CeramicSharp.Analyzers](https://www.nuget.org/packages/CeramicSharp.Analyzers) | 1.0.44 | Frank J. Mattia | CeramicSharp configurable C# formatting analyzers and code fixes. |
| 2026-12-31 07:05:10 | [ItsyBIT.Gwt](https://www.nuget.org/packages/ItsyBIT.Gwt) | 1.0.0 | Jocelyn Englund | Given/When/Then scenarios for pure event-sourced slices (Decide(history, comman… |
| 2026-12-31 07:05:11 | [ItsyBIT.Decisions](https://www.nuget.org/packages/ItsyBIT.Decisions) | 1.0.0 | Jocelyn Englund | Decision: what a pure event-sourced Decide(history, command) returns: the event… |
| 2026-12-31 07:05:12 | [ItsyBIT.Gwt.Beyond](https://www.nuget.org/packages/ItsyBIT.Gwt.Beyond) | 1.0.0 | Jocelyn Englund | Runs only the Given/When/Then scenarios a plan has, and lists the Decide/Projec… |
| 2026-12-31 07:08:26 | [Workspace.Prettier](https://www.nuget.org/packages/Workspace.Prettier) | 3.9.6 | Prettier contributors | Pinned Prettier formatter resources for Workspace |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
