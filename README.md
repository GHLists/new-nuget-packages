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

## Latest list — 2026-12-17 00:22 UTC

New packages created between 2026-12-16 23:19 UTC and 2026-12-17 00:22 UTC.

[Full CSV](data/new-nuget-packages-2026-12-17T00-22-43-102363Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-16 23:20:16 | [Universal.GenerativeAI.Inference.Cuda](https://www.nuget.org/packages/Universal.GenerativeAI.Inference.Cuda) | 1.0.0 | Andrew Ong | Optional NVIDIA CUDA matrix kernels for Universal.GenerativeAI.Inference. |
| 2026-12-16 23:20:27 | [Universal.GenerativeAI.Inference.Vulkan](https://www.nuget.org/packages/Universal.GenerativeAI.Inference.Vulkan) | 1.0.0 | Andrew Ong | Optional resident Vulkan matrix kernels for Universal.GenerativeAI.Inference. |
| 2026-12-16 23:23:18 | [ShelepovaLab5Package](https://www.nuget.org/packages/ShelepovaLab5Package) | 1.0.0 | Shelepova Varvara | Lab work 5: demonstration of public and internal access modifiers. |
| 2026-12-16 23:28:14 | [Dapplo.StripWolf.Barcodes](https://www.nuget.org/packages/Dapplo.StripWolf.Barcodes) | 1.0.0 | Dapplo | Comic barcode reading of StripWolf: the EAN-13 (ISBN or UPC) on a comic's back… |
| 2026-12-16 23:34:22 | [ZoneTree.Sql.Mapper](https://www.nuget.org/packages/ZoneTree.Sql.Mapper) | 1.0.0 | Ahmed Yasin Koculu | Source-generated, reflection-free SQL mapping for the native ZoneTree.Sql and Z… |
| 2026-12-16 23:35:48 | [IrisUI](https://www.nuget.org/packages/IrisUI) | 0.3.0 | LilNesquuik | Lightweight UI framework for SCP: Secret Laboratory LabAPI plugins, built on Di… |
| 2026-12-16 23:38:03 | [KokorAppLogger2026](https://www.nuget.org/packages/KokorAppLogger2026) | 1.0.1 | koko | Package Description |
| 2026-12-17 00:07:42 | [Patchbay.Modbus](https://www.nuget.org/packages/Patchbay.Modbus) | 1.1.0 | leberkas-org | Akka.Streams-based Modbus TCP client for Akka.NET |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
