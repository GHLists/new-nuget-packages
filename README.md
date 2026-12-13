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

## Latest list — 2026-12-13 04:21 UTC

New packages created between 2026-12-13 03:22 UTC and 2026-12-13 04:21 UTC.

[Full CSV](data/new-nuget-packages-2026-12-13T04-21-17-798043Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-13 03:43:50 | [Computerwelt.Unkernel.Gpu](https://www.nuget.org/packages/Computerwelt.Unkernel.Gpu) | 26.12.9200 | theolivenbaum | Optional host GPU for the Computerwelt Linux sandbox: a headless OpenGL ES cont… |
| 2026-12-13 04:05:07 | [KrapkaNet.Messaging.Routing](https://www.nuget.org/packages/KrapkaNet.Messaging.Routing) | 0.0.43-PR008-01 | Artem Dolya | Map routing keys to the message types registered for a consumer. |
| 2026-12-13 04:05:07 | [KrapkaNet.Handling.Commands.Abstractions](https://www.nuget.org/packages/KrapkaNet.Handling.Commands.Abstractions) | 0.0.43-PR008-01 | Artem Dolya | Contracts for typed command handlers, processors and the context of a command d… |
| 2026-12-13 04:05:11 | [KrapkaNet.Handling.DependencyInjection](https://www.nuget.org/packages/KrapkaNet.Handling.DependencyInjection) | 0.0.43-PR008-01 | Artem Dolya | Find the typed handlers of an assembly and register them in a dependency inject… |
| 2026-12-13 04:05:14 | [KrapkaNet.Handling.Context](https://www.nuget.org/packages/KrapkaNet.Handling.Context) | 0.0.43-PR008-01 | Artem Dolya | The ready-made handler context that pairs a request identifier with its typed i… |
| 2026-12-13 04:05:15 | [KrapkaNet.HealthChecks.AspNetCore](https://www.nuget.org/packages/KrapkaNet.HealthChecks.AspNetCore) | 0.0.43-PR008-01 | Artem Dolya | Map liveness and readiness probe endpoints in ASP.NET Core and register the hea… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
