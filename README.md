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

## Latest list — 2026-12-13 11:20 UTC

New packages created between 2026-12-13 10:18 UTC and 2026-12-13 11:20 UTC.

[Full CSV](data/new-nuget-packages-2026-12-13T11-20-33-444697Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-13 10:24:54 | [TedToolkit.Geometry.Tess](https://www.nuget.org/packages/TedToolkit.Geometry.Tess) | 2026.12.13 | TedToolkit | Geometry tessellation and mesh generation for TedToolkit.Geometry. |
| 2026-12-13 10:24:56 | [TedToolkit.Geometry](https://www.nuget.org/packages/TedToolkit.Geometry) | 2026.12.13 | TedToolkit | Managed double-precision geometry for .NET. |
| 2026-12-13 10:24:59 | [TedToolkit.Geometry.Record](https://www.nuget.org/packages/TedToolkit.Geometry.Record) | 2026.12.13 | TedToolkit | Serializable geometry records for TedToolkit.Geometry. |
| 2026-12-13 10:25:00 | [TedToolkit.Geometry.Sketch](https://www.nuget.org/packages/TedToolkit.Geometry.Sketch) | 2026.12.13 | TedToolkit | Managed sketch geometry and constraints for TedToolkit.Geometry. |
| 2026-12-13 10:25:01 | [TedToolkit.Geometry.Convert](https://www.nuget.org/packages/TedToolkit.Geometry.Convert) | 2026.12.13 | TedToolkit | Geometry conversion and STEP import for TedToolkit.Geometry. |
| 2026-12-13 10:25:02 | [TedToolkit.Geometry.Ops](https://www.nuget.org/packages/TedToolkit.Geometry.Ops) | 2026.12.13 | TedToolkit | Managed boundary representation operations for TedToolkit.Geometry. |
| 2026-12-13 10:33:17 | [ReadonlyDbContextGenerator.Design](https://www.nuget.org/packages/ReadonlyDbContextGenerator.Design) | 0.6.0 | Yevhen Cherkes | Writes the EF Core model manifest ({Context}.readonlymodel.json) that ReadonlyD… |
| 2026-12-13 11:01:46 | [Iyu.AI](https://www.nuget.org/packages/Iyu.AI) | 0.1.0 | iyulab | One model connection for a host and every AI feature in it: options, a start-up… |
| 2026-12-13 11:01:48 | [Iyu.AI.IronHive](https://www.nuget.org/packages/Iyu.AI.IronHive) | 0.1.0 | iyulab | The model provider for Iyu.AI over IronProw and IronHive: any OpenAI-compatible… |
| 2026-12-13 11:02:35 | [ScriptBeam](https://www.nuget.org/packages/ScriptBeam) | 0.1.0 | ngwes | Runs C# script text against a context object and returns a typed result, with c… |
| 2026-12-13 11:02:36 | [ScriptBeam.Authoring](https://www.nuget.org/packages/ScriptBeam.Authoring) | 0.1.0 | ngwes | Write ScriptBeam scripts as C# classes, with the help of the IDE: a source gene… |
| 2026-12-13 11:07:03 | [Forge.AI.InterCom](https://www.nuget.org/packages/Forge.AI.InterCom) | 0.1.0 | Zoltan Juhasz | A .NET tool for a requester and a reviewer AI agent that exchange letters in a… |
| 2026-12-13 11:09:08 | [monstermcGui](https://www.nuget.org/packages/monstermcGui) | 1.1.0 | MONSTERMC | A commercial, hand-built control library for VB.NET WinForms (targets .NET Fram… |
| 2026-12-13 11:11:02 | [AlamoEngineTools.PG.StarWarsGame.Localisation](https://www.nuget.org/packages/AlamoEngineTools.PG.StarWarsGame.Localisation) | 5.0.2 | Alamo Engine Tools and Contri… | Provides language definitions, an in-memory translation database, and format ad… |
| 2026-12-13 11:13:24 | [BalobinUniqueLogger](https://www.nuget.org/packages/BalobinUniqueLogger) | 1.0.0 | Балобин Тимофей Александрович | Package Description |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
