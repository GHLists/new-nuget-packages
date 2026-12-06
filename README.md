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

## Latest list — 2026-12-06 04:21 UTC

New packages created between 2026-12-06 03:21 UTC and 2026-12-06 04:21 UTC.

[Full CSV](data/new-nuget-packages-2026-12-06T04-21-33-4763Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-06 03:25:53 | [ZhileTime.Hope.AI.SemanticKernel](https://www.nuget.org/packages/ZhileTime.Hope.AI.SemanticKernel) | 13.2.0 | ZhileTime | HOPE modular application framework package: ZhileTime.Hope.AI.SemanticKernel. |
| 2026-12-06 03:27:02 | [ManagedILInterpreter](https://www.nuget.org/packages/ManagedILInterpreter) | 0.1.0 | YingFengTingYu | Pure managed IL interpreter for .NET and NativeAOT hosts. |
| 2026-12-06 03:28:39 | [Cronlyn.Scripts](https://www.nuget.org/packages/Cronlyn.Scripts) | 0.3.0 | Atypical Consulting | Cronlyn script jobs: run a Python script as a job, one supervised process per e… |
| 2026-12-06 03:30:02 | [BFC.Sprig](https://www.nuget.org/packages/BFC.Sprig) | 0.1.0-dev1 | Bruno Cruz | Runtime for sprig protocols: request/reply and pub/sub over ZeroMQ, with server… |
| 2026-12-06 03:30:05 | [BFC.Bonsai.Sprig](https://www.nuget.org/packages/BFC.Bonsai.Sprig) | 0.1.0-dev1 | Bruno Cruz | Bonsai operators for sprig protocols: Parse, Reply, Request, Publish, Raise. Pe… |
| 2026-12-06 04:00:13 | [ZhileTime.Hope.Http.FluentValidation](https://www.nuget.org/packages/ZhileTime.Hope.Http.FluentValidation) | 13.2.0 | ZhileTime | HOPE modular application framework package: ZhileTime.Hope.Http.FluentValidatio… |
| 2026-12-06 04:00:26 | [ZhileTime.Hope.LuckyPenny.AutoMapper](https://www.nuget.org/packages/ZhileTime.Hope.LuckyPenny.AutoMapper) | 13.2.0 | ZhileTime | HOPE modular application framework package: ZhileTime.Hope.LuckyPenny.AutoMappe… |
| 2026-12-06 04:02:29 | [Oxbow.Abstractions](https://www.nuget.org/packages/Oxbow.Abstractions) | 1.0.0 | rkingon | Oxbow's contracts without Npgsql or the runtime: job args, workers, IOxbowClien… |
| 2026-12-06 04:02:37 | [Oxbow.Cli](https://www.nuget.org/packages/Oxbow.Cli) | 1.0.0 | rkingon | The oxbow command: print Oxbow's schema SQL and grants, or apply the schema to… |
| 2026-12-06 04:02:41 | [Oxbow.Testing](https://www.nuget.org/packages/Oxbow.Testing) | 1.0.0 | rkingon | Test helpers for Oxbow: assert jobs were inserted, and run workers inline witho… |
| 2026-12-06 04:02:44 | [Oxbow.EntityFrameworkCore](https://www.nuget.org/packages/Oxbow.EntityFrameworkCore) | 1.0.0 | rkingon | Entity Framework Core integration for Oxbow: insert jobs in a DbContext's trans… |
| 2026-12-06 04:02:47 | [Oxbow.DataProtection](https://www.nuget.org/packages/Oxbow.DataProtection) | 1.0.0 | rkingon | Encrypts Oxbow job args at rest with ASP.NET Core Data Protection, with keyed u… |
| 2026-12-06 04:02:51 | [Oxbow](https://www.nuget.org/packages/Oxbow) | 1.0.0 | rkingon | A durable, Postgres-backed job queue for .NET, modeled on River. Transactional… |
| 2026-12-06 04:06:13 | [WeblitzPdf](https://www.nuget.org/packages/WeblitzPdf) | 2.0.0 | SSRS2 | Weblitz, by SSRS2: HTML, CSS and JavaScript to PDF from a .NET library, printed… |
| 2026-12-06 04:06:15 | [WeblitzPdf.AspNetCore](https://www.nuget.org/packages/WeblitzPdf.AspNetCore) | 2.0.0 | SSRS2 | Return a page rendered by WeblitzPdf (PDF, picture, Word, Excel, PowerPoint) fr… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
