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

## Latest list — 2026-12-30 22:20 UTC

New packages created between 2026-12-30 21:23 UTC and 2026-12-30 22:20 UTC.

[Full CSV](data/new-nuget-packages-2026-12-30T22-20-25-098776Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-30 21:27:04 | [coding-kit](https://www.nuget.org/packages/coding-kit) | 0.6.0 | WolfieLeader | First-party Roslyn security, reliability, and database analyzers (CK0000-CK0034… |
| 2026-12-30 21:34:57 | [Rowles.StrictMaths](https://www.nuget.org/packages/Rowles.StrictMaths) | 1.0.0 | Jordan Rowles | Portable exp, log, sqrt, sin and cos that return the same bits on every platfor… |
| 2026-12-30 21:34:58 | [Morphogenesis](https://www.nuget.org/packages/Morphogenesis) | 1.0.0 | Jordan Rowles | Reproducible two-dimensional Cellular Potts Model simulations of cells and tiss… |
| 2026-12-30 21:42:05 | [RoguelikeToolkit.DungeonGeneration](https://www.nuget.org/packages/RoguelikeToolkit.DungeonGeneration) | 0.1.0 | RoguelikeToolkit Contributors | Seeded dungeon generator for hex maps: hexagonal rooms, corridors, doors, an en… |
| 2026-12-30 21:44:50 | [AbraIdentity.Npgsql](https://www.nuget.org/packages/AbraIdentity.Npgsql) | 0.5.0 | Abrissirba | AbraIdentity's IIdentityStore and IIdentityCleanup on Postgres, with plain Npgs… |
| 2026-12-30 21:45:25 | [AbraTelemetry](https://www.nuget.org/packages/AbraTelemetry) | 0.1.0 | Abrissirba | OpenTelemetry for an ASP.NET Core app in one call: traces, metrics and logs ove… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
