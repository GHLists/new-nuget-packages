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

## Latest list — 2026-12-24 14:21 UTC

New packages created between 2026-12-24 13:22 UTC and 2026-12-24 14:21 UTC.

[Full CSV](data/new-nuget-packages-2026-12-24T14-21-43-645748Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-24 13:34:02 | [DotNetFence.AgentShield](https://www.nuget.org/packages/DotNetFence.AgentShield) | 1.2.0 | DotNetFence | AgentShield authorizes AI-requested application functions (for example IssueRef… |
| 2026-12-24 13:34:45 | [Ziarno](https://www.nuget.org/packages/Ziarno) | 0.2.0 | Damian Tarnowski | Core of Ziarno, an LLM layer on Microsoft.Extensions.AI: tasks routed to models… |
| 2026-12-24 13:34:49 | [Ziarno.Anthropic](https://www.nuget.org/packages/Ziarno.Anthropic) | 0.2.0 | Damian Tarnowski | Anthropic Claude provider for Ziarno over the raw Messages API (no SDK): adapti… |
| 2026-12-24 13:34:50 | [Ziarno.Generators](https://www.nuget.org/packages/Ziarno.Generators) | 0.2.0 | Damian Tarnowski | Source generator for Ziarno tools: [ZiarnoTool] on a method becomes an AIFuncti… |
| 2026-12-24 13:34:51 | [Ziarno.Google](https://www.nuget.org/packages/Ziarno.Google) | 0.2.0 | Damian Tarnowski | Google Gemini provider for Ziarno over raw HTTP, for Vertex AI (Application Def… |
| 2026-12-24 13:34:52 | [Ziarno.Ollama](https://www.nuget.org/packages/Ziarno.Ollama) | 0.2.0 | Damian Tarnowski | Local providers for Ziarno: Ollama native chat/embeddings, whisper.cpp speech-t… |
| 2026-12-24 13:34:53 | [Ziarno.OpenAI](https://www.nuget.org/packages/Ziarno.OpenAI) | 0.2.0 | Damian Tarnowski | OpenAI and Azure OpenAI provider for Ziarno over the raw Responses API (no SDK)… |
| 2026-12-24 13:34:58 | [DotNetFence.Guardrails](https://www.nuget.org/packages/DotNetFence.Guardrails) | 1.2.0 | DotNetFence | DotNetFence: a Defense-in-Depth AI-to-SQL pipeline suite enforcing zero-trust b… |
| 2026-12-24 13:35:20 | [DotNetFenceOutputGuard](https://www.nuget.org/packages/DotNetFenceOutputGuard) | 1.2.0 | DotNetFence | Free .NET component for AI and LLM applications. OutputGuard inspects and sanit… |
| 2026-12-24 13:35:36 | [DotNetFenceRagGuard](https://www.nuget.org/packages/DotNetFenceRagGuard) | 1.2.0 | DotNetFence | RagGuard inspects, authorizes and sanitizes retrieved document chunks before th… |
| 2026-12-24 13:59:30 | [LcdDriver.JonsboMs9132](https://www.nuget.org/packages/LcdDriver.JonsboMs9132) | 5.1.0 | machi_pon | JONSBO DS339 controller. |
| 2026-12-24 14:02:56 | [DeckX.Templates](https://www.nuget.org/packages/DeckX.Templates) | 1.0.0 | DeckX Development | Official dotnet new project templates for DeckX Control Pad (DX8K): Action Plug… |
| 2026-12-24 14:09:18 | [Pixmetron.ArchGuard](https://www.nuget.org/packages/Pixmetron.ArchGuard) | 0.5.0 | PixMetron | Zero-domain-dependency architecture fitness rules, metric-aware debt ratchet, a… |
| 2026-12-24 14:09:20 | [Pixmetron.ArchGuard.Cli](https://www.nuget.org/packages/Pixmetron.ArchGuard.Cli) | 0.5.0 | PixMetron | CLI and .NET tool companion for ArchGuard: static fitness checks, monotonic rat… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
