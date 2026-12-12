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

## Latest list — 2026-12-12 06:20 UTC

New packages created between 2026-12-12 05:20 UTC and 2026-12-12 06:20 UTC.

[Full CSV](data/new-nuget-packages-2026-12-12T06-20-15-808615Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-12 05:27:54 | [GeWuYou.GFramework.Gameplay.Common](https://www.nuget.org/packages/GeWuYou.GFramework.Gameplay.Common) | 2.1.0 | GFramework.Gameplay.Common | Embedded JSON data and event buffers. |
| 2026-12-12 05:27:55 | [GeWuYou.GFramework.Gameplay.Grid](https://www.nuget.org/packages/GeWuYou.GFramework.Gameplay.Grid) | 2.1.0 | GFramework.Gameplay.Grid | Grid coordinates and distance calculations. |
| 2026-12-12 05:27:57 | [GeWuYou.GFramework.Gameplay.Timing](https://www.nuget.org/packages/GeWuYou.GFramework.Gameplay.Timing) | 2.1.0 | GFramework.Gameplay.Timing | Fixed timing and deterministic simulation steps. |
| 2026-12-12 05:29:09 | [LiteAPI.AspNetCore](https://www.nuget.org/packages/LiteAPI.AspNetCore) | 2.5.0 | Nodirbek Abdulaxadov | Runs an ASP.NET Core app (Minimal API, controllers, middleware, DI — unchanged)… |
| 2026-12-12 06:07:09 | [AIGuiders.Platform.Authoring.Deck](https://www.nuget.org/packages/AIGuiders.Platform.Authoring.Deck) | 0.32.1 | AI Guiders | .deck grammar parser and IR (GUIDERS-ADR-0055 v0). |
| 2026-12-12 06:14:28 | [AIGuiders.Platform.Authoring.Emit.Abstractions](https://www.nuget.org/packages/AIGuiders.Platform.Authoring.Emit.Abstractions) | 0.32.1 | AI Guiders | gdlc quarry plugin registry contracts (GUIDERS-ADR-0059 §10, ATC-ADR-0002). |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
