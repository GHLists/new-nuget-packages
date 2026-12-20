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

## Latest list — 2026-12-20 00:20 UTC

New packages created between 2026-12-19 23:22 UTC and 2026-12-20 00:20 UTC.

[Full CSV](data/new-nuget-packages-2026-12-20T00-20-55-276817Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-19 23:26:25 | [TgBotFrame.Transmitter.Shared](https://www.nuget.org/packages/TgBotFrame.Transmitter.Shared) | 3.3.1 | TgBotFrame.Transmitter.Shared | Package Description |
| 2026-12-19 23:38:58 | [Agentics.Extensions.Aspire.Scaleway](https://www.nuget.org/packages/Agentics.Extensions.Aspire.Scaleway) | 0.7.2 | Poul Kjeldager Sørensen | Aspire hosting and emulator for Scaleway Generative APIs: AddScaleway(...) is t… |
| 2026-12-19 23:41:53 | [Mauve.Rpc](https://www.nuget.org/packages/Mauve.Rpc) | 0.1.0 | mauve | Bidirectional request and response runtime with session management for Mauve.Rp… |
| 2026-12-19 23:41:54 | [Mauve.Rpc.Protocol](https://www.nuget.org/packages/Mauve.Rpc.Protocol) | 0.1.0 | mauve | NativeAOT-compatible binary message framing and parsing for Mauve.Rpc. |
| 2026-12-19 23:41:56 | [Mauve.Rpc.Transport](https://www.nuget.org/packages/Mauve.Rpc.Transport) | 0.1.0 | mauve | Transport abstractions and framed connections for Mauve.Rpc. |
| 2026-12-19 23:41:57 | [Mauve.Rpc.Transport.Tcp](https://www.nuget.org/packages/Mauve.Rpc.Transport.Tcp) | 0.1.0 | mauve | TCP socket transport implementation for Mauve.Rpc. |
| 2026-12-19 23:41:59 | [Mauve.Rpc.Transport.Unix](https://www.nuget.org/packages/Mauve.Rpc.Transport.Unix) | 0.1.0 | mauve | Unix-domain socket transport implementation for Mauve.Rpc. |
| 2026-12-19 23:42:00 | [Mauve.Rpc.Bindings](https://www.nuget.org/packages/Mauve.Rpc.Bindings) | 0.1.0 | mauve | NativeAOT-compatible generated interface bindings for Mauve.Rpc. |
| 2026-12-19 23:50:05 | [FluentCMS.Rendering](https://www.nuget.org/packages/FluentCMS.Rendering) | 1.2.0 | FluentCMS | Renders FluentCMS content in an ASP.NET Core frontend that reads the Delivery A… |
| 2026-12-19 23:51:04 | [OpenScamDefense.Sdk](https://www.nuget.org/packages/OpenScamDefense.Sdk) | 1.0.0 | OpenScamDefense Contributors | Official .NET SDK and OpenScamGuard agent integration client for OpenScamDefens… |
| 2026-12-19 23:54:47 | [BlazorCrypto.Messaging](https://www.nuget.org/packages/BlazorCrypto.Messaging) | 0.2.0 | Joseph Thomas | End-to-end encrypted messages between two parties for Blazor WebAssembly on .NE… |
| 2026-12-19 23:56:28 | [AllyKZam.DotNet.Analyzers](https://www.nuget.org/packages/AllyKZam.DotNet.Analyzers) | 0.0.1 | Alison Perez | Code analyzers for use with Visual Studio and the .NET build tools. |
| 2026-12-20 00:05:17 | [Cosmos.Executable.ELF](https://www.nuget.org/packages/Cosmos.Executable.ELF) | 0.1.0 | SGCoder1 | An ELF loader for the COSMOS toolkit. |
| 2026-12-20 00:11:26 | [Laolaolulu.SerialPort](https://www.nuget.org/packages/Laolaolulu.SerialPort) | 0.1.1 | laolaolulu | Unified Windows x64 SDK for serial-port monitoring and virtual serial ports. |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
