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

## Latest list — 2026-12-20 12:20 UTC

New packages created between 2026-12-20 11:20 UTC and 2026-12-20 12:20 UTC.

[Full CSV](data/new-nuget-packages-2026-12-20T12-20-27-183947Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-20 11:23:26 | [GodotProfiler](https://www.nuget.org/packages/GodotProfiler) | 1.0.0 | Milan Steinbach | Measures what a Godot 4 project spends its frame on, per render pass and per dr… |
| 2026-12-20 11:28:38 | [Arc56.Generated.CosmicMorpheus.cozmc](https://www.nuget.org/packages/Arc56.Generated.CosmicMorpheus.cozmc) | 1.0.1.2026122011 | CosmicMorpheus | Generated ARC-56 Algorand smart-contract clients for CosmicMorpheus/cozmc. |
| 2026-12-20 11:38:59 | [KitStack.Audit.Sinks.File](https://www.nuget.org/packages/KitStack.Audit.Sinks.File) | 0.2.0 | ghaith100994 | Rolling JSON-Lines file sink for KitStack.Audit. Writes audit trails and activi… |
| 2026-12-20 11:54:13 | [NoMercy.Rune](https://www.nuget.org/packages/NoMercy.Rune) | 0.1.1 | NoMercy Entertainment | A server-driven UI engine for .NET. Pages are described as data and the engine… |
| 2026-12-20 11:54:30 | [DubUrl.MicroOrm](https://www.nuget.org/packages/DubUrl.MicroOrm) | 0.89.0 | Cédric L. Charlier | Package Description |
| 2026-12-20 11:54:33 | [DubUrl.Querying](https://www.nuget.org/packages/DubUrl.Querying) | 0.89.0 | Cédric L. Charlier | Package Description |
| 2026-12-20 11:59:19 | [Fuaran.RPC.Program](https://www.nuget.org/packages/Fuaran.RPC.Program) | 0.3.0 | Andrew J. Willshire | Fuaran.RPC.Program: deterministic Fuaran.RPC contract-to-Program effect-witness… |
| 2026-12-20 12:03:27 | [Motils.MonoGame.Gltf.Core](https://www.nuget.org/packages/Motils.MonoGame.Gltf.Core) | 1.0.0 | Will Motil | Core glTF GLB file parsing and scene data library for Motils.MonoGame.Gltf. |
| 2026-12-20 12:06:13 | [Motils.MonoGame.Gltf.Runtime](https://www.nuget.org/packages/Motils.MonoGame.Gltf.Runtime) | 1.0.0 | Will Motil | MonoGame model runtime for Motils.MonoGame.Gltf.Core: GLB loading into GPU reso… |
| 2026-12-20 12:08:10 | [EyeKit.Shell](https://www.nuget.org/packages/EyeKit.Shell) | 1.0.0 | Peter van de Pas | EyeKit.Shell: the parts of a window DataEye and InfoEye share, for Avalonia: th… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
