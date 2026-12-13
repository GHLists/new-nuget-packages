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

## Latest list — 2026-12-13 08:21 UTC

New packages created between 2026-12-13 07:20 UTC and 2026-12-13 08:21 UTC.

[Full CSV](data/new-nuget-packages-2026-12-13T08-21-57-297362Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-13 07:21:31 | [QNative](https://www.nuget.org/packages/QNative) | 1.10.1 | Quantag IT Solutions GmbH | Quantum functions for C# and .NET: run quantum circuits, find molecular ground… |
| 2026-12-13 07:51:40 | [Glacier.Sci](https://www.nuget.org/packages/Glacier.Sci) | 1.0.0 | Ian Cowley | Zero-allocation, SIMD-accelerated pure C# .NET 10 scientific computing library… |
| 2026-12-13 07:53:24 | [Glacier.Scrape](https://www.nuget.org/packages/Glacier.Scrape) | 1.0.0 | Ian Cowley | Pure C# .NET 10 zero-allocation HTML5/CSS selector engine, structured extractor… |
| 2026-12-13 07:53:29 | [Glacier.Vision](https://www.nuget.org/packages/Glacier.Vision) | 1.0.0 | Ian Cowley | Pure C# .NET 10 SIMD-accelerated classical Computer Vision engine with zero-all… |
| 2026-12-13 07:55:45 | [Glacier.Notebook.Core](https://www.nuget.org/packages/Glacier.Notebook.Core) | 1.0.0 | Ian Cowley | Pure C# .NET 10 Roslyn interactive notebook engine with persistent multi-cell s… |
| 2026-12-13 08:00:48 | [Iyu.BulkImport.EntityFrameworkCore](https://www.nuget.org/packages/Iyu.BulkImport.EntityFrameworkCore) | 0.1.0 | iyulab | Entity Framework Core adapter for Iyu.BulkImport - jobs, staged rows and the re… |
| 2026-12-13 08:00:50 | [Iyu.BulkImport](https://www.nuget.org/packages/Iyu.BulkImport) | 0.1.0 | iyulab | Host-neutral bulk import of tabular input - a declared template, typed conversi… |
| 2026-12-13 08:04:31 | [EncDotNet.S100.Addins.Protocol](https://www.nuget.org/packages/EncDotNet.S100.Addins.Protocol) | 0.32.0 | Phillip Hoff | Protobuf and gRPC wire contracts for EncDotNet.S100 out-of-process add-ins: cor… |
| 2026-12-13 08:04:32 | [EncDotNet.S100.Addins.Ais](https://www.nuget.org/packages/EncDotNet.S100.Addins.Ais) | 0.32.0 | Phillip Hoff | gRPC AIS add-in adapter (GrpcAisMessageSource and AisAddinManager) bridging out… |
| 2026-12-13 08:04:34 | [EncDotNet.S100.Addins.Host](https://www.nuget.org/packages/EncDotNet.S100.Addins.Host) | 0.32.0 | Phillip Hoff | Out-of-process gRPC add-in host runtime for EncDotNet.S100: manifest discovery… |
| 2026-12-13 08:04:38 | [EncDotNet.S100.Tracking](https://www.nuget.org/packages/EncDotNet.S100.Tracking) | 0.32.0 | Phillip Hoff | Source-agnostic maritime target tracking: plausibility gating, multi-source ded… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
