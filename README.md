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

## Latest list — 2026-12-12 08:18 UTC

New packages created between 2026-12-12 07:21 UTC and 2026-12-12 08:18 UTC.

[Full CSV](data/new-nuget-packages-2026-12-12T08-18-56-262758Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-12 07:23:47 | [Plugin.Maui.Realm](https://www.nuget.org/packages/Plugin.Maui.Realm) | 0.1.0 | Amin Parsa,Realm Inc. | A local object database for .NET MAUI apps on Android and iOS, built on Realm C… |
| 2026-12-12 07:40:29 | [Net4x.CompileTimeMapper](https://www.nuget.org/packages/Net4x.CompileTimeMapper) | 1.0.0.26346 | Piero Viano | Remove Automapper from your project. |
| 2026-12-12 07:40:32 | [Net4x.CompileTimeMapper.Generation.Core](https://www.nuget.org/packages/Net4x.CompileTimeMapper.Generation.Core) | 1.0.0.26346 | Piero Viano | The AutoMapper-free mapper generation core of CompileTimeMapper: a mapping mode… |
| 2026-12-12 07:40:35 | [Net4x.CompileTimeMapper.Generator](https://www.nuget.org/packages/Net4x.CompileTimeMapper.Generator) | 1.0.0.26346 | Piero Viano | Generates the mappers of a solution converted off AutoMapper at build time from… |
| 2026-12-12 07:57:18 | [EBitSaaS.Engine](https://www.nuget.org/packages/EBitSaaS.Engine) | 0.0.1 | System Administrator | Core services and infrastructure for EBit SaaS platform for dynamic CRUD operat… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
