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

## Latest list — 2026-12-04 04:20 UTC

New packages created between 2026-12-04 03:22 UTC and 2026-12-04 04:20 UTC.

[Full CSV](data/new-nuget-packages-2026-12-04T04-20-25-945836Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-04 03:24:03 | [Tetra3Sharp](https://www.nuget.org/packages/Tetra3Sharp) | 1.0.0 | Kyle Downs | An unofficial .NET port of tetra3rs 0.14.0, the tetra3 star-pattern plate solve… |
| 2026-12-04 03:24:59 | [mcusign](https://www.nuget.org/packages/mcusign) | 1.0.2 | josesimoes | mcusign is a .NET version of the image signing part of MCUboot's Python imgtool… |
| 2026-12-04 03:40:05 | [ppfd](https://www.nuget.org/packages/ppfd) | 0.1.6 | ppfd | Power Platform, but for developers who hate click-ops. Compiles ppfd projects i… |
| 2026-12-04 03:43:31 | [bottlenoselabs.GameEngine](https://www.nuget.org/packages/bottlenoselabs.GameEngine) | 26.12.0 | bottlenoselabs | What games are made of, on top of bottlenoselabs.SDL: 3D models from .glb files… |
| 2026-12-04 03:49:24 | [TikUltra](https://www.nuget.org/packages/TikUltra) | 1.0.0 | TikUltra | Official C# / .NET SDK for the TikUltra TikTok mobile API gateway. |
| 2026-12-04 03:52:50 | [Net10Audit](https://www.nuget.org/packages/Net10Audit) | 0.1.0 | Trần Quang Minh | Scans a .NET solution and writes a Markdown report of what needs to change to m… |
| 2026-12-04 03:55:32 | [Sc2Depot](https://www.nuget.org/packages/Sc2Depot) | 1.0.0 | ipax77 | Offline .NET 10 readers for StarCraft II Battle.net depot files. Supports S2GS… |
| 2026-12-04 03:56:04 | [Sc2Depot.Cli](https://www.nuget.org/packages/Sc2Depot.Cli) | 1.0.0 | ipax77 | Offline command-line JSON export for StarCraft II S2GS game summaries and plain… |
| 2026-12-04 04:00:41 | [BfTexSharp](https://www.nuget.org/packages/BfTexSharp) | 1.0.0 | Bladesaw Studios | DDS reading and writing, and BCn and ASTC decoding, for the textures in Nintend… |
| 2026-12-04 04:01:09 | [TabGen.StringUtils](https://www.nuget.org/packages/TabGen.StringUtils) | 1.0.0 | shjuka | Small, dependency-free string extension methods (Truncate, IsBlank, ...). |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
