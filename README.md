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

## Latest list — 2026-12-29 12:21 UTC

New packages created between 2026-12-29 11:20 UTC and 2026-12-29 12:21 UTC.

[Full CSV](data/new-nuget-packages-2026-12-29T12-21-33-920419Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-29 11:26:07 | [S3Sharp.RustFSRdma](https://www.nuget.org/packages/S3Sharp.RustFSRdma) | 1.1.0 | GXR | RustFS RDMA transfers for .NET 8, 9, 10 and 11 on Linux x64 only. Requires a NI… |
| 2026-12-29 11:26:14 | [S3Sharp.RustFSRdma.ILGPU](https://www.nuget.org/packages/S3Sharp.RustFSRdma.ILGPU) | 1.1.0 | GXR | ILGPU adapter for S3Sharp.RustFSRdma on .NET 8, 9, 10 and 11. RustFS RDMA is su… |
| 2026-12-29 11:31:20 | [G4.Xpath.Swing](https://www.nuget.org/packages/G4.Xpath.Swing) | 2026.12.29.18 | G4™ API Community | XPath 3.1 for Java Swing. Finds controls in a copied control tree through a sma… |
| 2026-12-29 11:35:22 | [BitMagic.Ca65Export](https://www.nuget.org/packages/BitMagic.Ca65Export) | 0.1.0 | Yazwh0 | Command line for BitMagic.Ca65Export: builds a BitMagic project and exports one… |
| 2026-12-29 11:35:41 | [Xtarwall.XDefend.Console](https://www.nuget.org/packages/Xtarwall.XDefend.Console) | 0.1.0 | Bhawesh Tibrewal | The Xtarwall console plug-in for the XDefend .NET guard (Xtarwall.XDefend): sig… |
| 2026-12-29 11:42:04 | [SkyCD.Runtime.PluginMarketplace](https://www.nuget.org/packages/SkyCD.Runtime.PluginMarketplace) | 0.1.0 | SkyCD contributors | Plugin marketplace, installation and runtime library for any .NET application. |
| 2026-12-29 11:51:33 | [Semanticus.Dax.Formatting](https://www.nuget.org/packages/Semanticus.Dax.Formatting) | 1.3.0 | Kane Snyder | Offline, zero-network, MIT C# DAX formatter built on Semanticus.Dax. Preserves… |
| 2026-12-29 11:51:33 | [Semanticus.Dax.Analysis](https://www.nuget.org/packages/Semanticus.Dax.Analysis) | 1.4.0 | Kane Snyder | Offline, zero-dependency MIT DAX lexical scope analysis, dependency extraction,… |
| 2026-12-29 11:53:44 | [MicroVM.NET.Runtime.win-x64](https://www.nuget.org/packages/MicroVM.NET.Runtime.win-x64) | 1.0.0 | Vishvaka Ranasinghe | Native runtime for MicroVM.NET on Windows x64: OpenVMM (MIT), a Linux guest ker… |
| 2026-12-29 11:53:58 | [MicroVM.NET.Runtime.osx-arm64](https://www.nuget.org/packages/MicroVM.NET.Runtime.osx-arm64) | 1.0.0 | Vishvaka Ranasinghe | Native runtime for MicroVM.NET on macOS with Apple silicon: OpenVMM (MIT), a Li… |
| 2026-12-29 11:54:32 | [MicroVM.NET.Runtime.linux-x64](https://www.nuget.org/packages/MicroVM.NET.Runtime.linux-x64) | 1.0.0 | Vishvaka Ranasinghe | Native runtime for MicroVM.NET on Linux x64 with KVM: OpenVMM (MIT), a Linux gu… |
| 2026-12-29 11:54:52 | [MicroVM.NET.Runtime.linux-arm64](https://www.nuget.org/packages/MicroVM.NET.Runtime.linux-arm64) | 1.0.0 | Vishvaka Ranasinghe | Native runtime for MicroVM.NET on Linux arm64 with KVM: OpenVMM (MIT), a Linux… |
| 2026-12-29 11:55:11 | [MicroVM.NET](https://www.nuget.org/packages/MicroVM.NET) | 1.0.0 | Vishvaka Ranasinghe | Boot Docker/OCI images as Linux VMs from .NET, with OpenVMM as the VMM: run com… |
| 2026-12-29 12:09:38 | [SkyCD.Runtime.Environments](https://www.nuget.org/packages/SkyCD.Runtime.Environments) | 0.1.0 | SkyCD contributors | Headless execution environment management for .NET applications. |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
