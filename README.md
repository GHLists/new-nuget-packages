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

## Latest list — 2026-12-10 22:21 UTC

New packages created between 2026-12-10 21:19 UTC and 2026-12-10 22:21 UTC.

[Full CSV](data/new-nuget-packages-2026-12-10T22-21-02-945024Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-10 21:21:50 | [HPD-Agent.Providers.Audio.SmartTurn](https://www.nuget.org/packages/HPD-Agent.Providers.Audio.SmartTurn) | 0.9.8 | HPD-Research,Einstein Essibu | Pipecat Smart Turn v3 as an HPD agent's end-of-turn provider, over HPD-Audio.Tu… |
| 2026-12-10 21:22:09 | [HPD-Agent.Voice](https://www.nuget.org/packages/HPD-Agent.Voice) | 0.9.8 | HPD-Research,Einstein Essibu | Phone and browser calls to agents on the HPD agent runtime: one channel per cal… |
| 2026-12-10 21:22:10 | [HPD-Agent.Voice.AspNetCore](https://www.nuget.org/packages/HPD-Agent.Voice.AspNetCore) | 0.9.8 | HPD-Research,Einstein Essibu | ASP.NET Core hosting for calls to a hosted HPD agent runtime: the call host, it… |
| 2026-12-10 21:22:11 | [HPD-Agent.Workflows](https://www.nuget.org/packages/HPD-Agent.Workflows) | 0.9.8 | HPD-Research,Einstein Essibu | Agent workflows on the HPD agent runtime, built on HPD-Graph. |
| 2026-12-10 21:22:12 | [HPD-Agent.Workflows.AspNetCore](https://www.nuget.org/packages/HPD-Agent.Workflows.AspNetCore) | 0.9.8 | HPD-Research,Einstein Essibu | ASP.NET Core routes for the workflows of a hosted HPD agent runtime. |
| 2026-12-10 21:22:13 | [HPD-Agent.Workflows.HpdBase](https://www.nuget.org/packages/HPD-Agent.Workflows.HpdBase) | 0.9.8 | HPD-Research,Einstein Essibu | HPD Base-backed workflow store and queue. |
| 2026-12-10 21:30:24 | [Logibooks.Wb.FreightForwardApi](https://www.nuget.org/packages/Logibooks.Wb.FreightForwardApi) | 0.3.0 | Maxim Samsonov | Wildberries Freight Forward API client for Logibooks. |
| 2026-12-10 21:31:17 | [Alm4Dataverse.XrmToolBox](https://www.nuget.org/packages/Alm4Dataverse.XrmToolBox) | 1.5.2 | Rob Wood and ALM4Dataverse pr… | Set up ALM4Dataverse or open its project dashboard inside XrmToolBox. The tool… |
| 2026-12-10 21:34:38 | [Facturas.Net.Cli](https://www.nuget.org/packages/Facturas.Net.Cli) | 0.0.1 | German Udaeta | Unofficial .NET SDK for ARCA electronic invoicing. Not affiliated with or endor… |
| 2026-12-10 21:34:39 | [Facturas.Net](https://www.nuget.org/packages/Facturas.Net) | 0.0.1 | German Udaeta | Unofficial .NET SDK for ARCA electronic invoicing. Not affiliated with or endor… |
| 2026-12-10 21:34:39 | [Facturas.Net.Extensions.DependencyInjection](https://www.nuget.org/packages/Facturas.Net.Extensions.DependencyInjection) | 0.0.1 | German Udaeta | Unofficial .NET SDK for ARCA electronic invoicing. Not affiliated with or endor… |
| 2026-12-10 21:44:11 | [Arc56.Generated.ayushmhatre14.fake-product-detectation](https://www.nuget.org/packages/Arc56.Generated.ayushmhatre14.fake-product-detectation) | 1.0.1.2026121021 | ayushmhatre14 | Generated ARC-56 Algorand smart-contract clients for ayushmhatre14/fake-product… |
| 2026-12-10 21:56:19 | [DICodeGenerator.Library](https://www.nuget.org/packages/DICodeGenerator.Library) | 1.0.1 | Spinoza | Incremental source generator for DI service registrations. |
| 2026-12-10 21:59:52 | [DICodeGenerator.Abstracts](https://www.nuget.org/packages/DICodeGenerator.Abstracts) | 1.0.1 | Spinoza | Attributes and lifecycle enums for DICodeGenerator. |
| 2026-12-10 22:03:16 | [Cronitor.Sdk.Serilog](https://www.nuget.org/packages/Cronitor.Sdk.Serilog) | 2.1.0 | Cronitor | Official Cronitor Serilog sink: captures Serilog errors as Cronitor events and… |
| 2026-12-10 22:07:28 | [UE3VM](https://www.nuget.org/packages/UE3VM) | 1.0.1 | Viktor Legodzinski | Hooking, bytecode editing, decompilation and reflection for the Unreal Engine 3… |
| 2026-12-10 22:07:30 | [UE3VM.Cli](https://www.nuget.org/packages/UE3VM.Cli) | 1.0.1 | Viktor Legodzinski | ue3vm-cli: decompile, diff, search and export a captured UnrealScript corpus, a… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
