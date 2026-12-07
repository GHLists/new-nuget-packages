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

## Latest list — 2026-12-07 01:20 UTC

New packages created between 2026-12-07 00:19 UTC and 2026-12-07 01:20 UTC.

[Full CSV](data/new-nuget-packages-2026-12-07T01-20-23-395635Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-07 00:21:23 | [DiffUtils.Core](https://www.nuget.org/packages/DiffUtils.Core) | 0.3.12 | diffutils.net contributors | A managed port of GNU diffutils 3.12: diff, cmp, diff3 and sdiff with the outpu… |
| 2026-12-07 00:21:24 | [DiffUtils.Hosting](https://www.nuget.org/packages/DiffUtils.Hosting) | 0.3.12 | diffutils.net contributors | Host settings and the System.IO file system for DiffUtils.Core, taken from the… |
| 2026-12-07 00:24:17 | [ContractGate.Adapters.AspNetCore](https://www.nuget.org/packages/ContractGate.Adapters.AspNetCore) | 0.1.0 | Contract Gate contributors | Contract Gate adapter for ASP.NET Core minimal APIs and controllers: builds the… |
| 2026-12-07 00:24:17 | [ContractGate.Infrastructure](https://www.nuget.org/packages/ContractGate.Infrastructure) | 0.1.0 | Contract Gate contributors | Contract Gate infrastructure: OpenAPI (JSON/YAML), GraphQL SDL and protobuf par… |
| 2026-12-07 00:24:18 | [ContractGate.Adapters.Swashbuckle](https://www.nuget.org/packages/ContractGate.Adapters.Swashbuckle) | 0.1.0 | Contract Gate contributors | Contract Gate adapter for ASP.NET Core + Swashbuckle: produces the normalized c… |
| 2026-12-07 00:24:18 | [ContractGate.Domain](https://www.nuget.org/packages/ContractGate.Domain) | 0.1.0 | Contract Gate contributors | Contract Gate domain: normalized contract model, change classification, gate po… |
| 2026-12-07 00:24:19 | [ContractGate.Tool](https://www.nuget.org/packages/ContractGate.Tool) | 0.1.0 | Contract Gate contributors | contract-gate .NET tool: API breaking-change and event schema gates. |
| 2026-12-07 00:24:20 | [ContractGate.Adapters.NSwag](https://www.nuget.org/packages/ContractGate.Adapters.NSwag) | 0.1.0 | Contract Gate contributors | Contract Gate adapter for ASP.NET Core + NSwag: produces the normalized contrac… |
| 2026-12-07 00:24:20 | [ContractGate.Application](https://www.nuget.org/packages/ContractGate.Application) | 0.1.0 | Contract Gate contributors | Contract Gate application layer: use cases and the ports that schema-source ada… |
| 2026-12-07 00:28:16 | [Cloudfort.Tez](https://www.nuget.org/packages/Cloudfort.Tez) | 0.1.0 | Cloudfort.Tez | .NET client SDK for the Tez realtime engine (UDP or WebSocket tunnel) |
| 2026-12-07 00:30:27 | [SharpSCTP](https://www.nuget.org/packages/SharpSCTP) | 0.0.1 | Lukas Volf | SCTP (RFC 9260) over any datagram transport, of partial reliability (RFC 3758)… |
| 2026-12-07 00:37:55 | [DemaConsulting.YamlLint](https://www.nuget.org/packages/DemaConsulting.YamlLint) | 0.1.0 | DEMA Consulting | DEMA Consulting YamlLint library for linting and fixing YAML files |
| 2026-12-07 00:37:55 | [DemaConsulting.YamlLint.Tool](https://www.nuget.org/packages/DemaConsulting.YamlLint.Tool) | 0.1.0 | DEMA Consulting | DEMA Consulting YamlLint command-line tool |
| 2026-12-07 00:39:30 | [Viga](https://www.nuget.org/packages/Viga) | 1.0.0 | novama | Core building blocks for .NET applications: results, extensions and common prim… |
| 2026-12-07 00:39:33 | [Viga.Logging](https://www.nuget.org/packages/Viga.Logging) | 1.0.0 | novama | Logging settings that bind from configuration (console, file, Loki) and redacti… |
| 2026-12-07 00:41:01 | [Corely.DeviceLink](https://www.nuget.org/packages/Corely.DeviceLink) | 1.0.0 | Corely.DeviceLink | The API side of the Corely device link: Ed25519 device signatures as a Corely.S… |
| 2026-12-07 00:41:53 | [Viga.Logging.Serilog](https://www.nuget.org/packages/Viga.Logging.Serilog) | 1.0.0 | novama | Configures Serilog from Viga.Logging settings: console, rolling file and Grafan… |
| 2026-12-07 00:41:54 | [Viga.Hosting](https://www.nuget.org/packages/Viga.Hosting) | 1.0.0 | novama | Helpers for the .NET generic host: the kind of environment (development, testin… |
| 2026-12-07 00:43:24 | [Cloudfort.Top](https://www.nuget.org/packages/Cloudfort.Top) | 0.1.0 | Cloudfort.Top | .NET client SDK for the Top leaderboard, ranking and matchmaking service |
| 2026-12-07 00:48:39 | [Viga.IO](https://www.nuget.org/packages/Viga.IO) | 1.0.0 | novama | File and stream utilities for .NET: checksums, portable file names and paths, f… |
| 2026-12-07 00:49:09 | [Viga.Configuration](https://www.nuget.org/packages/Viga.Configuration) | 1.0.0 | novama | Configuration helpers for Microsoft.Extensions.Configuration: ${VAR} substituti… |
| 2026-12-07 00:49:22 | [Viga.Camera](https://www.nuget.org/packages/Viga.Camera) | 1.0.0 | novama | Camera capture without UI on Windows, Linux and macOS, built on OpenCvSharp: li… |
| 2026-12-07 00:51:49 | [Viga.Windows](https://www.nuget.org/packages/Viga.Windows) | 1.0.0 | novama | Windows information without UI: a hardware fingerprint and hardware details fro… |
| 2026-12-07 00:58:29 | [Qwen3TTS](https://www.nuget.org/packages/Qwen3TTS) | 0.1.1 | dongfangzhizhu | Qwen3-TTS 的纯 C/CUDA 原生推理引擎与 .NET 封装（不依赖 Python）。支持预置音色、指令式音色设计与参考音频音色复制，Windows… |
| 2026-12-07 00:58:55 | [Levee.Identity](https://www.nuget.org/packages/Levee.Identity) | 0.8.0 | rkingon | The .NET framework that keeps your AI in check: wrong code fails the build with… |
| 2026-12-07 01:09:25 | [AwAUI](https://www.nuget.org/packages/AwAUI) | 0.1.1 | AwAUI | AwAUI metapackage: core runtime, default software renderer, text stack, standar… |
| 2026-12-07 01:11:45 | [yallroad](https://www.nuget.org/packages/yallroad) | 0.0.1 | Fixin Labs LLC | Y'all Road: fast diff and merge by Fixin Labs. Coming soon. |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
