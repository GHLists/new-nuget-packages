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

## Latest list — 2026-12-16 14:22 UTC

New packages created between 2026-12-16 13:19 UTC and 2026-12-16 14:22 UTC.

[Full CSV](data/new-nuget-packages-2026-12-16T14-22-24-269715Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-16 13:24:44 | [SkyCD.Resource.Icons.LlmBackends](https://www.nuget.org/packages/SkyCD.Resource.Icons.LlmBackends) | 0.2.3 | SkyCD contributors | Multi-resolution icons for identifying local LLM backends. |
| 2026-12-16 13:25:12 | [SkyCD.Resource.Icons.Lobe](https://www.nuget.org/packages/SkyCD.Resource.Icons.Lobe) | 6.21.0.1 | SkyCD contributors | Lobe Icons static SVG, PNG, WebP, and avatar artwork embedded for offline use i… |
| 2026-12-16 13:37:50 | [Fuaran.StreamStore](https://www.nuget.org/packages/Fuaran.StreamStore) | 0.1.0 | Andrew J. Willshire | Fuaran.StreamStore: one storage port for a named, append-only stream. A store k… |
| 2026-12-16 13:37:51 | [Fuaran.StreamStore.Bound](https://www.nuget.org/packages/Fuaran.StreamStore.Bound) | 0.1.0 | Andrew J. Willshire | Fuaran.StreamStore.Bound: binds a hash-chained record of any kind to a Fuaran.S… |
| 2026-12-16 13:37:51 | [Fuaran.StreamStore.Files](https://www.nuget.org/packages/Fuaran.StreamStore.Files) | 0.1.0 | Andrew J. Willshire | Fuaran.StreamStore.Files: the file store for Fuaran.StreamStore. A directory wi… |
| 2026-12-16 13:37:52 | [Fuaran.StreamStore.Sqlite](https://www.nuget.org/packages/Fuaran.StreamStore.Sqlite) | 0.1.0 | Andrew J. Willshire | Fuaran.StreamStore.Sqlite: the SQLite store for Fuaran.StreamStore. One databas… |
| 2026-12-16 13:37:53 | [Fuaran.StreamStore.Testing](https://www.nuget.org/packages/Fuaran.StreamStore.Testing) | 0.1.0 | Andrew J. Willshire | Fuaran.StreamStore.Testing: the law kit for Fuaran.StreamStore stores. The laws… |
| 2026-12-16 13:39:41 | [SolveSpace.Net.CAM](https://www.nuget.org/packages/SolveSpace.Net.CAM) | 0.1.0-preview1 | viachpaliy | CAM algorithms (drop-cutter, push-cutter, waterline) ported from freecamlib / o… |
| 2026-12-16 13:49:59 | [SkyCD.IO.OpticalDrives](https://www.nuget.org/packages/SkyCD.IO.OpticalDrives) | 1.0.1 | SkyCD contributors | Cross-platform optical drive discovery and ejection. |
| 2026-12-16 13:50:03 | [SkyCD.UI.Sounds](https://www.nuget.org/packages/SkyCD.UI.Sounds) | 0.1.1 | MekDrop | Native desktop sound cues for Windows, macOS, and Linux. |
| 2026-12-16 13:51:16 | [SkyCD.Native.Sqlite2](https://www.nuget.org/packages/SkyCD.Native.Sqlite2) | 0.1.2.2817 | SkyCD contributors | Read-only .NET access to legacy SQLite 2 databases with bundled native librarie… |
| 2026-12-16 13:59:36 | [SkyCD.IO.FileSystem](https://www.nuget.org/packages/SkyCD.IO.FileSystem) | 1.2.1 | SkyCD contributors | Path, stream and authorized file utilities shared by SkyCD and its plugins. |
| 2026-12-16 14:07:43 | [Istarnova.EfCore](https://www.nuget.org/packages/Istarnova.EfCore) | 1.2.7 | The Istarnova Contributors | Entity Framework Core building blocks shared by the applications: base entity a… |
| 2026-12-16 14:13:22 | [SolidSnake.GameTools](https://www.nuget.org/packages/SolidSnake.GameTools) | 1.0.0 | SolidSnake | Game utilities for instructional use. |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
