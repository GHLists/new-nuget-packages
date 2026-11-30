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

## Latest list — 2026-11-30 15:22 UTC

New packages created between 2026-11-30 14:21 UTC and 2026-11-30 15:22 UTC.

[Full CSV](data/new-nuget-packages-2026-11-30T15-22-13-016661Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-11-30 14:27:00 | [Csag.Extensions.DataSeeding.Abstractions](https://www.nuget.org/packages/Csag.Extensions.DataSeeding.Abstractions) | 3.0.0 | collana solutions AG | The contracts of Csag.Extensions.DataSeeding: the ISeed and ISeeder interfaces… |
| 2026-11-30 14:30:36 | [MkvBlockCipher](https://www.nuget.org/packages/MkvBlockCipher) | 0.0.0 | MkvBlockCipher | Unofficial, unaudited .NET implementation of the MKV block cipher: single-block… |
| 2026-11-30 14:38:52 | [Sunmeat.Lens](https://www.nuget.org/packages/Sunmeat.Lens) | 1.0.0 | Олександр Загоруйко | See beyond the code. Inspect .NET types, objects and assemblies, generate UML a… |
| 2026-11-30 14:39:32 | [Sunmeat.Lens.Raster](https://www.nuget.org/packages/Sunmeat.Lens.Raster) | 1.0.0 | Олександр Загоруйко | High-resolution PNG and JPEG export for Sunmeat.Lens diagrams, with the same la… |
| 2026-11-30 14:40:13 | [Sunmeat.Lens.Roslyn](https://www.nuget.org/packages/Sunmeat.Lens.Roslyn) | 1.0.0 | Олександр Загоруйко | Optional Roslyn-based C# source, project and solution analysis for Sunmeat.Lens. |
| 2026-11-30 14:42:54 | [Bluehands.StructuralDiff](https://www.nuget.org/packages/Bluehands.StructuralDiff) | 1.0.0 | Implemented with 💙 by bluehan… | Source-generated structural comparisons with typed property paths for immutable… |
| 2026-11-30 14:58:50 | [MoreFortniteReplayDecompression.OozSharp](https://www.nuget.org/packages/MoreFortniteReplayDecompression.OozSharp) | 3.0.0 | SL-x-TnT, Shiqan, Cristiano31… | Optional managed Oodle (Kraken) decompressor for MoreFortniteReplayDecompressio… |
| 2026-11-30 14:59:31 | [DominiqueBoerner.Meerkat.Abstractions](https://www.nuget.org/packages/DominiqueBoerner.Meerkat.Abstractions) | 1.3.0 | Dominique Börner | The contracts a Meerkat widget implements, and the theme of the shell. Referenc… |
| 2026-11-30 14:59:33 | [DominiqueBoerner.Meerkat.Ssh](https://www.nuget.org/packages/DominiqueBoerner.Meerkat.Ssh) | 1.3.0 | Dominique Börner | SSH access and the shared list of machines for Meerkat widgets that reach other… |
| 2026-11-30 15:08:48 | [Indice.Scalefin.KybModule](https://www.nuget.org/packages/Indice.Scalefin.KybModule) | 2.41.0 | Indice Platform | Package Description |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
