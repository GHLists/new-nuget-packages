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

## Latest list — 2026-12-11 20:20 UTC

New packages created between 2026-12-11 19:19 UTC and 2026-12-11 20:20 UTC.

[Full CSV](data/new-nuget-packages-2026-12-11T20-20-22-038348Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-11 19:20:45 | [DotNetDiag.HealthChecks.Azure.KeyVault.Certificates](https://www.nuget.org/packages/DotNetDiag.HealthChecks.Azure.KeyVault.Certificates) | 11.0.6 | Xabaril Contributors | HealthChecks.Azure.KeyVault.Certificates is the health check package for Azure… |
| 2026-12-11 19:23:43 | [Stowpot.Client](https://www.nuget.org/packages/Stowpot.Client) | 0.1.0 | Stowpot contributors | Typed .NET client for the Stowpot REST API. |
| 2026-12-11 19:27:49 | [Pikcube.TempoLib](https://www.nuget.org/packages/Pikcube.TempoLib) | 0.0.1 | Pikcube | Async patching library for .net |
| 2026-12-11 19:37:59 | [Toolbox.NeoVeldrid](https://www.nuget.org/packages/Toolbox.NeoVeldrid) | 1.0.0 | Javier "Ciberman" Mora | A low-level, hardware-accelerated graphics and compute library for .NET, with b… |
| 2026-12-11 19:39:58 | [Toolbox.NeoVeldridSPIRV](https://www.nuget.org/packages/Toolbox.NeoVeldridSPIRV) | 1.0.0 | Javier "Ciberman" Mora | SPIR-V cross-compilation for NeoVeldrid using Silk.NET. Compiles GLSL to SPIR-V… |
| 2026-12-11 20:08:05 | [Stilo.Diagrams](https://www.nuget.org/packages/Stilo.Diagrams) | 1.0.0 | Francesco Paolo Passaro | Stilo Diagrams - Blazor diagram editor with shapes, connectors, templates, data… |
| 2026-12-11 20:08:46 | [Progmasoft.InvokeLibZstd.NET](https://www.nuget.org/packages/Progmasoft.InvokeLibZstd.NET) | 1.6.0.1 | Progmasoft | libzstd's stable API (zstd.h, zdict.h, zstd_errors.h) one to one, as P/Invoke d… |
| 2026-12-11 20:09:34 | [UsePurple.Sdk](https://www.nuget.org/packages/UsePurple.Sdk) | 1.0.0 | Fuse Labs | purple licensing and updates: activation, offline checks with signed replies (E… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
