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

## Latest list — 2026-12-28 21:19 UTC

New packages created between 2026-12-28 20:19 UTC and 2026-12-28 21:19 UTC.

[Full CSV](data/new-nuget-packages-2026-12-28T21-19-05-567732Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-28 20:26:58 | [MicroXml](https://www.nuget.org/packages/MicroXml) | 1.0.1 | Michael Ganss | A minimal XML library for .NET optimized for Native AOT and small binary size. |
| 2026-12-28 20:27:13 | [MasonLab.Lookups.EntityFrameworkCore](https://www.nuget.org/packages/MasonLab.Lookups.EntityFrameworkCore) | 0.2.0 | MasonLab | Lookup sets read from Entity Framework Core tables for MasonLab.Lookups: regist… |
| 2026-12-28 20:39:03 | [EasyReasy.Plugins](https://www.nuget.org/packages/EasyReasy.Plugins) | 1.0.0 | Adam Tovatt | Loads plugins into an ASP.NET Core server from folders at startup: services, co… |
| 2026-12-28 20:39:31 | [Shmuelie.Dsc.Tools.Store](https://www.nuget.org/packages/Shmuelie.Dsc.Tools.Store) | 1.4.0 | Shmueli Englard | Windows DSC v3 CLI and JSON-RPC 2.0 resource tool hosting Shmuelie.Dsc.Store re… |
| 2026-12-28 20:39:39 | [Shmuelie.Dsc.Resources.Shmuelie.Store](https://www.nuget.org/packages/Shmuelie.Dsc.Resources.Shmuelie.Store) | 1.4.0 | Shmueli Englard | Strongly-typed, NativeAOT-compatible .NET 10 & .NET 11 DSC v3 resource models a… |
| 2026-12-28 20:51:56 | [MeshTopologyToolkit.TreeGen](https://www.nuget.org/packages/MeshTopologyToolkit.TreeGen) | 0.0.108 | MeshTopologyToolkit contribut… | Reader of TreeGen Studio engine files (.treegen: procedural trees with levels o… |
| 2026-12-28 21:12:50 | [Std.LibSodium.NativeAssets.Linux](https://www.nuget.org/packages/Std.LibSodium.NativeAssets.Linux) | 1.0.23 | Jake Helfert | The native libsodium library for Linux (glibc), x64 and arm64. |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
