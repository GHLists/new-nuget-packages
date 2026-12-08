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

## Latest list — 2026-12-08 08:21 UTC

New packages created between 2026-12-08 07:19 UTC and 2026-12-08 08:21 UTC.

[Full CSV](data/new-nuget-packages-2026-12-08T08-21-15-669394Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-08 07:25:10 | [Kthoms.Operaton.ExternalTaskClient](https://www.nuget.org/packages/Kthoms.Operaton.ExternalTaskClient) | 0.1.0 | Karsten Thoms | External task client for Operaton: long-polling fetch-and-lock workers over the… |
| 2026-12-08 07:32:16 | [AutoUnit](https://www.nuget.org/packages/AutoUnit) | 0.1.0 | ramasuke | Header-only C++20 strong typedefs. One line (AUTO_UNIT(Hp, int, Additive \| Comp… |
| 2026-12-08 07:35:41 | [FSharp.SkillAnalyzers](https://www.nuget.org/packages/FSharp.SkillAnalyzers) | 0.1.0 | Angel Munoz and contributors | F# analyzers derived from F# engineering skills (async composition, nullness le… |
| 2026-12-08 07:35:41 | [FSharp.SkillAnalyzers.Opinionated](https://www.nuget.org/packages/FSharp.SkillAnalyzers.Opinionated) | 0.1.0 | Angel Munoz and contributors | Opt-in opinionated F# analyzers for function parameter shapes, service module l… |
| 2026-12-08 07:35:42 | [FSharp.SkillAnalyzers.NativeAot](https://www.nuget.org/packages/FSharp.SkillAnalyzers.NativeAot) | 0.1.0 | Angel Munoz and contributors | Opt-in F# analyzers for .NET Native AOT (PublishAot) pitfalls: printf value hol… |
| 2026-12-08 07:40:30 | [HigLabo.X](https://www.nuget.org/packages/HigLabo.X) | 10.0.0 | Higty | X API v2 client library (excluding Ads API). |
| 2026-12-08 07:47:46 | [MapperDynamic](https://www.nuget.org/packages/MapperDynamic) | 1.1.0 | Muhammet Munzur Alhiyami | Maps entities to DTOs with expressions checked at start-up: one map gives the S… |
| 2026-12-08 07:47:47 | [MapperDynamic.Querying](https://www.nuget.org/packages/MapperDynamic.Querying) | 1.1.0 | Muhammet Munzur Alhiyami | List plans for MapperDynamic maps on EF Core: filters on source columns as SQL… |
| 2026-12-08 07:48:25 | [ZarLib.x64](https://www.nuget.org/packages/ZarLib.x64) | 0.20.0 | Martin Bammer | .NET bindings for the ZAR archive library. Requires the native czarlib library,… |
| 2026-12-08 07:48:51 | [ZarLib.arm64](https://www.nuget.org/packages/ZarLib.arm64) | 0.20.0 | Martin Bammer | .NET bindings for the ZAR archive library. Requires the native czarlib library,… |
| 2026-12-08 07:59:03 | [EmiruntumMathHelper.Lab5](https://www.nuget.org/packages/EmiruntumMathHelper.Lab5) | 1.0.0 | Emiruntum | Package Description |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
