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

## Latest list — 2026-12-22 23:22 UTC

New packages created between 2026-12-22 22:21 UTC and 2026-12-22 23:22 UTC.

[Full CSV](data/new-nuget-packages-2026-12-22T23-22-25-069735Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-22 22:33:05 | [N0.IrohNet.Safe](https://www.nuget.org/packages/N0.IrohNet.Safe) | 0.101.14 | N0.IrohNet.Safe | Safe, idiomatic connection layer over the raw N0.IrohNet FFI bindings for the i… |
| 2026-12-22 22:41:37 | [SoftwareThingies.AutoInjector](https://www.nuget.org/packages/SoftwareThingies.AutoInjector) | 1.0.2 | Software Thingies | Attribute-based registration of services and options for Microsoft.Extensions.D… |
| 2026-12-22 22:49:45 | [NextDotnet.ServerActions](https://www.nuget.org/packages/NextDotnet.ServerActions) | 0.1.2 | NextDotnet.ServerActions | Next.js Server Actions implemented in .NET: write C# methods, call them from Re… |
| 2026-12-22 22:58:16 | [ChunkProcessing.Hdf5](https://www.nuget.org/packages/ChunkProcessing.Hdf5) | 0.1.0 | Jon Sporring | HDF5 dataset region reading and writing. |
| 2026-12-22 22:58:18 | [ChunkProcessing.Tiff](https://www.nuget.org/packages/ChunkProcessing.Tiff) | 0.1.0 | Jon Sporring | TIFF and BigTIFF page reading and writing. |
| 2026-12-22 22:58:19 | [ChunkProcessing.Zarr](https://www.nuget.org/packages/ChunkProcessing.Zarr) | 0.1.0 | Jon Sporring | Local Zarr v3 storage blocks and resident arrays. |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
