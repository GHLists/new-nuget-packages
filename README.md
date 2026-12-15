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

## Latest list — 2026-12-15 17:19 UTC

New packages created between 2026-12-15 16:21 UTC and 2026-12-15 17:19 UTC.

[Full CSV](data/new-nuget-packages-2026-12-15T17-19-32-654537Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-15 16:38:43 | [JavaScriptSharp](https://www.nuget.org/packages/JavaScriptSharp) | 1.0.0 | Joel Christner | JavaScriptSharp is a simple library to integrate JavaScript code into your appl… |
| 2026-12-15 16:40:04 | [PANiXiDA.Core.ArchitectureTests.Presentation.Http](https://www.nuget.org/packages/PANiXiDA.Core.ArchitectureTests.Presentation.Http) | 1.0.7 | PANiXiDA | Reusable architecture tests for HTTP endpoint groups in .NET applications. |
| 2026-12-15 16:40:25 | [OSKSoft.OSKPugPdf](https://www.nuget.org/packages/OSKSoft.OSKPugPdf) | 0.9.0 | Samuele Gaggioli (from the wo… | Drop-in replacement of PugPdf and OSKSoft.OSKPugPdf.Legacy that converts HTML t… |
| 2026-12-15 16:47:01 | [ReindeerRenderingKernel](https://www.nuget.org/packages/ReindeerRenderingKernel) | 0.1.0-alpha | Ian Johnson | A layered graph layout engine derived from the layered algorithm of the Eclipse… |
| 2026-12-15 16:51:30 | [Orkosi](https://www.nuget.org/packages/Orkosi) | 0.1.0 | Orkosi | The official .NET library for the Orkosi API: create products, run tasks, publi… |
| 2026-12-15 17:00:29 | [Wiaoj.Idempotency.StackExchangeRedis](https://www.nuget.org/packages/Wiaoj.Idempotency.StackExchangeRedis) | 0.5.9-alpha | wiaoj | Redis-backed idempotency storage. |
| 2026-12-15 17:00:39 | [Wiaoj.DistributedCounter.StackExchangeRedis](https://www.nuget.org/packages/Wiaoj.DistributedCounter.StackExchangeRedis) | 0.5.9-alpha | wiaoj | Redis-backed distributed counters for Wiaoj.DistributedCounter. |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
