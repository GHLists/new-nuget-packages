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

## Latest list — 2026-12-27 12:21 UTC

New packages created between 2026-12-27 11:22 UTC and 2026-12-27 12:21 UTC.

[Full CSV](data/new-nuget-packages-2026-12-27T12-21-55-011396Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-27 11:30:45 | [Docent.Client](https://www.nuget.org/packages/Docent.Client) | 0.5.0 | iyulab | The client of docent, the document knowledge layer for .NET: one API for an ins… |
| 2026-12-27 11:33:52 | [Pinqponq.Identity.Sessions](https://www.nuget.org/packages/Pinqponq.Identity.Sessions) | 1.0.0 | Pinqponq | Sign in on a new device by approving a one-time code on a signed-in device, and… |
| 2026-12-27 11:47:54 | [DylansTechStack.Pro.Search](https://www.nuget.org/packages/DylansTechStack.Pro.Search) | 0.90.0 | Dylan Snel | Search over the records of several modules. [Searchable] marks a class, and IsS… |
| 2026-12-27 11:47:56 | [DylansTechStack.Pro.Search.EntityFramework](https://www.nuget.org/packages/DylansTechStack.Pro.Search.EntityFramework) | 0.90.0 | Dylan Snel | Searches the classes with [Searchable] of every registered context on Postgres.… |
| 2026-12-27 11:59:54 | [Mu.Infrastructure.Persistence.Marten](https://www.nuget.org/packages/Mu.Infrastructure.Persistence.Marten) | 0.3.0 | Paul Martins | PostgreSQL event storage for Mu aggregates using Marten. |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
