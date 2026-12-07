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

## Latest list — 2026-12-07 05:20 UTC

New packages created between 2026-12-07 04:19 UTC and 2026-12-07 05:20 UTC.

[Full CSV](data/new-nuget-packages-2026-12-07T05-20-18-471326Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-07 04:21:26 | [DemaConsulting.AgentKit.Agents.ChatClient](https://www.nuget.org/packages/DemaConsulting.AgentKit.Agents.ChatClient) | 0.1.0 | DEMA Consulting | Builds a Microsoft Agent Framework agent from any Microsoft.Extensions.AI IChat… |
| 2026-12-07 04:21:27 | [DemaConsulting.AgentKit.Agents.Copilot](https://www.nuget.org/packages/DemaConsulting.AgentKit.Agents.Copilot) | 0.1.0 | DEMA Consulting | A Microsoft Agent Framework AIAgent on a GitHub Copilot runtime AgentKit starts… |
| 2026-12-07 04:21:28 | [DemaConsulting.AgentKit.Agents.Ollama](https://www.nuget.org/packages/DemaConsulting.AgentKit.Agents.Ollama) | 0.1.0 | DEMA Consulting | Reports the context window an Ollama server will enforce for a model, and which… |
| 2026-12-07 04:21:29 | [DemaConsulting.AgentKit.Core](https://www.nuget.org/packages/DemaConsulting.AgentKit.Core) | 0.1.0 | DEMA Consulting | Policy primitives and guarded tool construction for building safe AI agent tool… |
| 2026-12-07 04:21:30 | [DemaConsulting.AgentKit.Tools](https://www.nuget.org/packages/DemaConsulting.AgentKit.Tools) | 0.1.0 | DEMA Consulting | A general-purpose pack of guarded tool families for AI agents, composed through… |
| 2026-12-07 04:21:31 | [DemaConsulting.AgentKit.Tools.Visual](https://www.nuget.org/packages/DemaConsulting.AgentKit.Tools.Visual) | 0.1.0 | DEMA Consulting | Guarded image, document and diagram tools for AI agents - read, view, crop and… |
| 2026-12-07 04:36:27 | [DemaConsulting.Rendering.CanvasNet](https://www.nuget.org/packages/DemaConsulting.Rendering.CanvasNet) | 0.3.0 | DEMA Consulting | CanvasNet raster renderers (PNG and JPEG) for the DEMA Consulting rendering lib… |
| 2026-12-07 04:49:26 | [Mochi.CLI](https://www.nuget.org/packages/Mochi.CLI) | 0.1.0 | Javier Sarmiento | Cross-platform declarative UI framework for .NET |
| 2026-12-07 04:49:27 | [Mochi.UI.Controls](https://www.nuget.org/packages/Mochi.UI.Controls) | 0.1.0 | Javier Sarmiento | Package Description |
| 2026-12-07 04:49:28 | [Mochi.UI.Core](https://www.nuget.org/packages/Mochi.UI.Core) | 0.1.0 | Javier Sarmiento | Package Description |
| 2026-12-07 04:49:29 | [Mochi.UI.Hosting.Avalonia](https://www.nuget.org/packages/Mochi.UI.Hosting.Avalonia) | 0.1.0 | Javier Sarmiento | Package Description |
| 2026-12-07 04:49:30 | [Mochi.UI.Layout](https://www.nuget.org/packages/Mochi.UI.Layout) | 0.1.0 | Javier Sarmiento | Package Description |
| 2026-12-07 04:49:31 | [Mochi.UI.MVVM](https://www.nuget.org/packages/Mochi.UI.MVVM) | 0.1.0 | Javier Sarmiento | Package Description |
| 2026-12-07 04:49:32 | [Mochi.UI.Navigation](https://www.nuget.org/packages/Mochi.UI.Navigation) | 0.1.0 | Javier Sarmiento | Package Description |
| 2026-12-07 04:49:33 | [Mochi.UI.Runtime](https://www.nuget.org/packages/Mochi.UI.Runtime) | 0.1.0 | Javier Sarmiento | Package Description |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
