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

## Latest list — 2026-12-19 11:19 UTC

New packages created between 2026-12-19 10:23 UTC and 2026-12-19 11:19 UTC.

[Full CSV](data/new-nuget-packages-2026-12-19T11-19-36-268781Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-19 10:23:47 | [Projections.Ast](https://www.nuget.org/packages/Projections.Ast) | 0.1.0 | AlexHedley | Review C# AST changes with snapshots, reports, and visualizations. |
| 2026-12-19 10:34:29 | [Fuaran.Trust](https://www.nuget.org/packages/Fuaran.Trust) | 0.1.0 | Andrew J. Willshire | Fuaran.Trust: pure, formally verified governance evaluators for disclosure, pop… |
| 2026-12-19 10:50:00 | [ITSA.Caching](https://www.nuget.org/packages/ITSA.Caching) | 1.0.0 | ITSA | In-memory caching library with version-based cache invalidation for .NET applic… |
| 2026-12-19 10:52:37 | [Synker.MudMotion.Generative](https://www.nuget.org/packages/Synker.MudMotion.Generative) | 0.1.0-preview | Fazzani | Validated, streaming declarative interfaces for MudMotion and Blazor. |
| 2026-12-19 10:53:36 | [Magicalizer.Templates](https://www.nuget.org/packages/Magicalizer.Templates) | 7.0.0 | Dmitry Sikorsky | The template of a Magicalizer app (dotnet new magicalizer): a REST API web appl… |
| 2026-12-19 10:53:50 | [ITSA.Excel](https://www.nuget.org/packages/ITSA.Excel) | 1.0.0 | ITSA | Excel export library for .NET applications using EPPlus. |
| 2026-12-19 10:54:07 | [BinHexReader](https://www.nuget.org/packages/BinHexReader) | 1.0.0 | Hugh Bellamy | A lightweight .NET library for reading BinHex 4.0 (.hqx) files: the file name,… |
| 2026-12-19 10:54:14 | [MacBinaryReader](https://www.nuget.org/packages/MacBinaryReader) | 1.0.0 | Hugh Bellamy | A lightweight .NET library for reading MacBinary I, II and III files: the heade… |
| 2026-12-19 10:54:39 | [AppleSingleReader](https://www.nuget.org/packages/AppleSingleReader) | 1.0.0 | Hugh Bellamy | A lightweight .NET library for reading AppleSingle and AppleDouble files: the f… |
| 2026-12-19 10:59:42 | [NuanceLabs.Api](https://www.nuget.org/packages/NuanceLabs.Api) | 1.0.10 | Panoramic Data Limited | An unofficial, typed .NET client for the Nuance Labs API (AI avatar conversatio… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
