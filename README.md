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

## Latest list — 2026-12-24 21:20 UTC

New packages created between 2026-12-24 20:22 UTC and 2026-12-24 21:20 UTC.

[Full CSV](data/new-nuget-packages-2026-12-24T21-20-53-434614Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-24 20:33:21 | [Vibe.UI.FluentValidation](https://www.nuget.org/packages/Vibe.UI.FluentValidation) | 1.0.0-beta | Narcoleptic Fox | Lets Vibe.UI read labels, required and limits from FluentValidation validators,… |
| 2026-12-24 20:37:20 | [KHost.Abstractions](https://www.nuget.org/packages/KHost.Abstractions) | 1.6.0 | Michael Riddle | Contracts KHost is built on, and what a plugin is built against. |
| 2026-12-24 20:37:20 | [KHost.Common](https://www.nuget.org/packages/KHost.Common) | 1.6.0 | Michael Riddle | Helpers shared by KHost and the plugins it loads. |
| 2026-12-24 20:52:03 | [WhoCanCall](https://www.nuget.org/packages/WhoCanCall) | 0.1.0 | Maciej Woźniczka | Tests who can call which endpoint. Reads the endpoints of a running ASP.NET Cor… |
| 2026-12-24 20:57:38 | [BorrowedTorch.OpenXR.Simulator](https://www.nuget.org/packages/BorrowedTorch.OpenXR.Simulator) | 0.1.0 | Vladyslav Pysarenko | A VR headset for those who have none at hand: an OpenXR runtime of its own, fou… |
| 2026-12-24 21:03:36 | [AioMcp.Plugins.MlIntelligence.HuggingFace](https://www.nuget.org/packages/AioMcp.Plugins.MlIntelligence.HuggingFace) | 1.0.0 | aio-plugins | Hugging Face Hub integration for the AIO ML Intelligence AI container (aio.ml-i… |
| 2026-12-24 21:03:38 | [AioMcp.Plugins.MlIntelligence.PyTorch](https://www.nuget.org/packages/AioMcp.Plugins.MlIntelligence.PyTorch) | 1.0.0 | aio-plugins | PyTorch specialist plugin for the AIO ML Intelligence container: registers the… |
| 2026-12-24 21:03:45 | [AioMcp.Plugins.MlIntelligence.Evaluation](https://www.nuget.org/packages/AioMcp.Plugins.MlIntelligence.Evaluation) | 1.0.0 | aio-plugins | Model evaluation specialist sub-plugin for the AIO ML Intelligence root contain… |
| 2026-12-24 21:03:45 | [AioMcp.Plugins.MlIntelligence.TensorFlow](https://www.nuget.org/packages/AioMcp.Plugins.MlIntelligence.TensorFlow) | 1.0.0 | aio-plugins | TensorFlow specialist plugin for the AIO ML Intelligence container: TensorFlow… |
| 2026-12-24 21:03:48 | [AioMcp.Plugins.MlIntelligence.Datasets](https://www.nuget.org/packages/AioMcp.Plugins.MlIntelligence.Datasets) | 1.0.0 | aio-plugins | Dataset engineering plugin for AIO MCP: deterministic CSV/TSV/JSONL/JSON profil… |
| 2026-12-24 21:04:01 | [AioMcp.Plugins.MlIntelligence.Llm](https://www.nuget.org/packages/AioMcp.Plugins.MlIntelligence.Llm) | 1.0.0 | aio-plugins | Knowledge and discipline plugin for LLM development in the AIO MCP ML Intellige… |
| 2026-12-24 21:08:26 | [MasonLab.AspNetCore.AppLinks](https://www.nuget.org/packages/MasonLab.AspNetCore.AppLinks) | 0.1.0 | MasonLab | Serves Android App Links (/.well-known/assetlinks.json) and Apple universal lin… |
| 2026-12-24 21:08:27 | [ExamHelper.DemoKit](https://www.nuget.org/packages/ExamHelper.DemoKit) | 1.0.1 | ExamHelper | Справочник команд и готовых решений для .NET 8 |
| 2026-12-24 21:08:31 | [MasonLab.AdMob.Verification](https://www.nuget.org/packages/MasonLab.AdMob.Verification) | 0.1.0 | MasonLab | Server-side verification (SSV) of Google AdMob rewarded-ad callbacks for .NET:… |
| 2026-12-24 21:08:39 | [NeuralAudio](https://www.nuget.org/packages/NeuralAudio) | 0.2.0 | Mike Oliphant | Runs neural network models of guitar amplifiers and effects in real time: Neura… |
| 2026-12-24 21:08:45 | [MasonLab.DomainVerification](https://www.nuget.org/packages/MasonLab.DomainVerification) | 0.1.0 | MasonLab | Prove a customer controls a domain with a DNS TXT record: issue a random token… |
| 2026-12-24 21:09:45 | [AioMcp.Plugins.MlIntelligence.Onnx](https://www.nuget.org/packages/AioMcp.Plugins.MlIntelligence.Onnx) | 1.0.0 | aio-plugins | ONNX specialist plugin for the AIO MCP AI container: registers ONNX as an infer… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
