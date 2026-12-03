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

## Latest list — 2026-12-03 02:21 UTC

New packages created between 2026-12-03 01:20 UTC and 2026-12-03 02:21 UTC.

[Full CSV](data/new-nuget-packages-2026-12-03T02-21-30-279188Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-03 01:34:56 | [BC.Fluxify.Dto](https://www.nuget.org/packages/BC.Fluxify.Dto) | 0.3.1-bc | Beta-Core Productions | Beta-Core fork of Fluxify — .NET library for Fluxer bots, with channel-type and… |
| 2026-12-03 01:34:57 | [BC.Fluxify.Voice](https://www.nuget.org/packages/BC.Fluxify.Voice) | 0.3.1-bc | Beta-Core Productions | Beta-Core fork of Fluxify — .NET library for Fluxer bots, with channel-type and… |
| 2026-12-03 01:34:58 | [BC.Fluxify.Bot](https://www.nuget.org/packages/BC.Fluxify.Bot) | 0.3.1-bc | Beta-Core Productions | Beta-Core fork of Fluxify — .NET library for Fluxer bots, with channel-type and… |
| 2026-12-03 01:34:58 | [BC.Fluxify.Gateway](https://www.nuget.org/packages/BC.Fluxify.Gateway) | 0.3.1-bc | Beta-Core Productions | Beta-Core fork of Fluxify — .NET library for Fluxer bots, with channel-type and… |
| 2026-12-03 01:34:59 | [BC.Fluxify.Core](https://www.nuget.org/packages/BC.Fluxify.Core) | 0.3.1-bc | Beta-Core Productions | Beta-Core fork of Fluxify — .NET library for Fluxer bots, with channel-type and… |
| 2026-12-03 01:35:00 | [BC.Fluxify.Rest](https://www.nuget.org/packages/BC.Fluxify.Rest) | 0.3.1-bc | Beta-Core Productions | Beta-Core fork of Fluxify — .NET library for Fluxer bots, with channel-type and… |
| 2026-12-03 01:35:01 | [BC.Fluxify.AspNetCore.Authentication](https://www.nuget.org/packages/BC.Fluxify.AspNetCore.Authentication) | 0.3.1-bc | Beta-Core Productions | Beta-Core fork of Fluxify — .NET library for Fluxer bots, with channel-type and… |
| 2026-12-03 01:35:02 | [BC.Fluxify.Application](https://www.nuget.org/packages/BC.Fluxify.Application) | 0.3.1-bc | Beta-Core Productions | Beta-Core fork of Fluxify — .NET library for Fluxer bots, with channel-type and… |
| 2026-12-03 01:35:03 | [BC.Fluxify.Commands](https://www.nuget.org/packages/BC.Fluxify.Commands) | 0.3.1-bc | Beta-Core Productions | Beta-Core fork of Fluxify — .NET library for Fluxer bots, with channel-type and… |
| 2026-12-03 01:36:51 | [Universal.ScrapingBee.Client](https://www.nuget.org/packages/Universal.ScrapingBee.Client) | 1.0.0 | Andrew Ong | Client for the ScrapingBee scraping, search, Amazon, Walmart, ChatGPT, Gemini,… |
| 2026-12-03 01:36:56 | [SmallPython](https://www.nuget.org/packages/SmallPython) | 0.10.1 | Ju Lin | A small Python 3.15 engine written in C11, in your .NET process: each Interpret… |
| 2026-12-03 01:36:57 | [SmallPython.Worker](https://www.nuget.org/packages/SmallPython.Worker) | 0.10.1 | Ju Lin | Small Python, a small Python 3.15 engine written in C11, in a sandboxed worker… |
| 2026-12-03 01:58:22 | [QuickbaseDotNet.Mcp](https://www.nuget.org/packages/QuickbaseDotNet.Mcp) | 0.1.0 | Srinivas Bhogavalli | MCP server for Quickbase. Lets Claude, Copilot and Cursor read Quickbase data a… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
