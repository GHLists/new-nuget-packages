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

## Latest list — 2026-12-05 21:20 UTC

New packages created between 2026-12-05 20:20 UTC and 2026-12-05 21:20 UTC.

[Full CSV](data/new-nuget-packages-2026-12-05T21-20-19-154918Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-05 20:22:05 | [TdNylonPaySrc](https://www.nuget.org/packages/TdNylonPaySrc) | 0.0.1 | TdNylonPay | NylonPay Sdk |
| 2026-12-05 20:22:41 | [GTABridge.VC](https://www.nuget.org/packages/GTABridge.VC) | 1.0.1 | ete-okkk | SDK en C# para crear plugins de GTA Vice City 1.0 EN (wrapper de plugin-sdk). I… |
| 2026-12-05 20:23:26 | [GTABridge.VC.Templates](https://www.nuget.org/packages/GTABridge.VC.Templates) | 1.0.1 | ete-okkk | Plantilla `dotnet new` para crear un plugin de GTA Vice City 1.0 EN con GTABrid… |
| 2026-12-05 20:36:22 | [Animal.Multiplayer](https://www.nuget.org/packages/Animal.Multiplayer) | 1.0.0 | Gary E. Kellstrom, III | Simple room-based multiplayer for games: a WebSocket relay protocol, a client t… |
| 2026-12-05 20:36:30 | [Animal.Casino.HorseRacing](https://www.nuget.org/packages/Animal.Casino.HorseRacing) | 1.0.0 | Gary E. Kellstrom, III | Horse racing for MonoGame casino games, on top of Animal.Casino: race cards wit… |
| 2026-12-05 20:36:31 | [Animal.Casino.RocketChicken](https://www.nuget.org/packages/Animal.Casino.RocketChicken) | 1.0.0 | Gary E. Kellstrom, III | Rocket Chicken for MonoGame casino games, on top of Animal.Casino: a rising-mul… |
| 2026-12-05 20:36:35 | [Animal.Casino.HamsterBall](https://www.nuget.org/packages/Animal.Casino.HamsterBall) | 1.0.0 | Gary E. Kellstrom, III | Hamster Ball for MonoGame casino games, on top of Animal.Casino: a hamster roll… |
| 2026-12-05 20:47:09 | [sdd](https://www.nuget.org/packages/sdd) | 1.3.0 | Mavalogic | SDD-Kit CLI v1.3 — modes classic & agile, vérification exécutable, MCP natif, h… |
| 2026-12-05 20:52:32 | [LevelUp.Bifrost.Contracts](https://www.nuget.org/packages/LevelUp.Bifrost.Contracts) | 0.1.0 | Levelup Software | Portable Bifrost wire contracts and JSON Schema. |
| 2026-12-05 20:58:38 | [WinWizard](https://www.nuget.org/packages/WinWizard) | 1.0.0 | shadudiix | A lightweight, designer-friendly Wizard control for Windows Forms on .NET 8 and… |
| 2026-12-05 20:59:02 | [LevelUp.Bifrost.Agents](https://www.nuget.org/packages/LevelUp.Bifrost.Agents) | 4.0.0 | Levelup Software | Standalone inference workers and typed evidence. |
| 2026-12-05 20:59:04 | [LevelUp.Bifrost.AspNetCore](https://www.nuget.org/packages/LevelUp.Bifrost.AspNetCore) | 4.0.0 | Levelup Software | Authenticated ASP.NET Core endpoints for Bifrost service jobs. |
| 2026-12-05 20:59:07 | [LevelUp.Bifrost.Client](https://www.nuget.org/packages/LevelUp.Bifrost.Client) | 4.0.0 | Levelup Software | Typed HTTP client for Bifrost service jobs. |
| 2026-12-05 20:59:16 | [LevelUp.Bifrost.Knowledge](https://www.nuget.org/packages/LevelUp.Bifrost.Knowledge) | 4.0.0 | Levelup Software | Scoped ontology queries and actions. Add the storage or embeddings provider sel… |
| 2026-12-05 20:59:19 | [LevelUp.Bifrost.Mcp](https://www.nuget.org/packages/LevelUp.Bifrost.Mcp) | 4.0.0 | Levelup Software | Inbound ontology tools and outbound worker tools over the shared MCP SDK. |
| 2026-12-05 20:59:22 | [LevelUp.Bifrost.Quartz](https://www.nuget.org/packages/LevelUp.Bifrost.Quartz) | 4.0.0 | Levelup Software | Clustered Quartz wakeups for the Strategos schedule journal. |
| 2026-12-05 20:59:27 | [LevelUp.Bifrost.Schema](https://www.nuget.org/packages/LevelUp.Bifrost.Schema) | 4.0.0 | Levelup Software | Versioned EF Core migrations for Bifrost PostgreSQL stores. |
| 2026-12-05 20:59:50 | [LevelUp.Bifrost.Testing](https://www.nuget.org/packages/LevelUp.Bifrost.Testing) | 4.0.0 | Levelup Software | Deterministic time, transaction barriers, and controlled redelivery for testing… |
| 2026-12-05 21:14:32 | [PostgresREST.Contracts](https://www.nuget.org/packages/PostgresREST.Contracts) | 0.1.0 | PostgresREST contributors | Schema metadata and policy extension contracts for PostgresREST. |
| 2026-12-05 21:14:37 | [PostgresREST](https://www.nuget.org/packages/PostgresREST) | 0.1.0 | PostgresREST contributors | Embed PostgreSQL schema-driven CRUD and routine REST endpoints in ASP.NET Core. |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
