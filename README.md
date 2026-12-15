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

## Latest list — 2026-12-15 01:20 UTC

New packages created between 2026-12-15 00:20 UTC and 2026-12-15 01:20 UTC.

[Full CSV](data/new-nuget-packages-2026-12-15T01-20-15-897947Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-15 00:21:01 | [Iyu.DocumentQuery.FluxIndex](https://www.nuget.org/packages/Iyu.DocumentQuery.FluxIndex) | 0.1.0 | iyulab | The FluxIndex index for Iyu.DocumentQuery, on FluxIndex's PostgreSQL (pgvector)… |
| 2026-12-15 00:21:02 | [Iyu.DocumentQuery](https://www.nuget.org/packages/Iyu.DocumentQuery) | 0.1.0 | iyulab | Evidence from an application's own documents, limited to what the caller may se… |
| 2026-12-15 00:21:47 | [Mediana.Codecs.Vc3](https://www.nuget.org/packages/Mediana.Codecs.Vc3) | 0.1.91 | Vadim Belov | Managed multimedia building blocks for .NET. |
| 2026-12-15 00:22:26 | [Mediana.Containers.Vc3](https://www.nuget.org/packages/Mediana.Containers.Vc3) | 0.1.91 | Vadim Belov | Managed elementary VC-3 stream reader for DNxHD and DNxHR. |
| 2026-12-15 00:27:17 | [QClr.TFLite](https://www.nuget.org/packages/QClr.TFLite) | 0.2.2-preview | Allister Beharry | TensorFlow Lite for C# on QNX, on QCLR's Mono runtime: load .tflite models, run… |
| 2026-12-15 00:32:48 | [White.Domain](https://www.nuget.org/packages/White.Domain) | 1.0.0 | White.Domain | Package Description |
| 2026-12-15 00:36:34 | [Testando_123_Alberto_PackecReport_Generator](https://www.nuget.org/packages/Testando_123_Alberto_PackecReport_Generator) | 1.0.0 | Prof Vinícius Costa Santos | A library for generating reports in various formats. |
| 2026-12-15 00:38:08 | [NeuralCodecs.Core](https://www.nuget.org/packages/NeuralCodecs.Core) | 0.5.0 | Dillion Lowry | Shared abstractions for NeuralCodecs: codec and text-to-speech interfaces, audi… |
| 2026-12-15 00:38:36 | [NeuralCodecs.Onnx](https://www.nuget.org/packages/NeuralCodecs.Onnx) | 0.5.0 | Dillion Lowry | ONNX Runtime engine for NeuralCodecs: neural audio codecs (DAC, SNAC, Mimi, NeM… |
| 2026-12-15 00:38:57 | [NeuralCodecs.Onnx.CPU](https://www.nuget.org/packages/NeuralCodecs.Onnx.CPU) | 0.5.0 | Dillion Lowry | CPU runtime for NeuralCodecs.Onnx. Brings in the ONNX Runtime and ONNX Runtime… |
| 2026-12-15 00:39:17 | [NeuralCodecs.Onnx.GPU.Windows](https://www.nuget.org/packages/NeuralCodecs.Onnx.GPU.Windows) | 0.5.0 | Dillion Lowry | CUDA runtime for NeuralCodecs.Onnx on Windows x64. Brings in the ONNX Runtime 1… |
| 2026-12-15 00:39:32 | [NeuralCodecs.Onnx.GPU.Linux](https://www.nuget.org/packages/NeuralCodecs.Onnx.GPU.Linux) | 0.5.0 | Dillion Lowry | CUDA runtime for NeuralCodecs.Onnx on Linux x64. Brings in the ONNX Runtime 1.3… |
| 2026-12-15 00:43:39 | [Skail.Platform.Runtime.Testing](https://www.nuget.org/packages/Skail.Platform.Runtime.Testing) | 2.3.2 | Skail | Package Description |
| 2026-12-15 00:45:27 | [StrictTime.Analyzers](https://www.nuget.org/packages/StrictTime.Analyzers) | 0.2.0 | StrictTime | Roslyn diagnostics for selected unsafe DateTime conversions and comparisons. |
| 2026-12-15 00:47:52 | [StevanFreeborn.Extensions.Configuration.Secure](https://www.nuget.org/packages/StevanFreeborn.Extensions.Configuration.Secure) | 0.0.0 | Stevan Freeborn | A secure, encrypted configuration provider for .NET applications with AES-GCM e… |
| 2026-12-15 00:47:53 | [StevanFreeborn.Extensions.Configuration.Secure.Cli](https://www.nuget.org/packages/StevanFreeborn.Extensions.Configuration.Secure.Cli) | 0.0.0 | Stevan Freeborn | CLI tool for managing encrypted configuration values used by StevanFreeborn.Ext… |
| 2026-12-15 00:51:52 | [CacheKit.Memory](https://www.nuget.org/packages/CacheKit.Memory) | 0.1.0 | Felipe Rogério Name | A minimal CacheKit for your application. |
| 2026-12-15 00:53:05 | [NeuralCodecs.Torch](https://www.nuget.org/packages/NeuralCodecs.Torch) | 0.5.0 | Dillion Lowry | Neural audio codec implementations in .NET. |
| 2026-12-15 01:00:43 | [BYO.Plugin.Agents](https://www.nuget.org/packages/BYO.Plugin.Agents) | 1.3.0-gbbd654d7d1 | softwareworkercom | Agentic Software Factory agents for SoftwareWorker BYO (Build Your Own) CLI. |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
