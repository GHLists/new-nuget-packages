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

## Latest list — 2026-12-06 21:20 UTC

New packages created between 2026-12-06 20:19 UTC and 2026-12-06 21:20 UTC.

[Full CSV](data/new-nuget-packages-2026-12-06T21-20-18-772522Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-06 20:20:28 | [Umbraco.Community.Dictionary.ImportExport](https://www.nuget.org/packages/Umbraco.Community.Dictionary.ImportExport) | 18.0.0 | Justin Neville | Adds a dashboard to the Umbraco Translation section to export every dictionary… |
| 2026-12-06 20:22:10 | [SptDataDiff.Cli](https://www.nuget.org/packages/SptDataDiff.Cli) | 0.2.1 | TerribleTurtle | Global .NET 10 CLI tool for Single Player Tarkov (SPT / Escape from Tarkov) to… |
| 2026-12-06 20:50:59 | [DemaConsulting.PartOfSpeech](https://www.nuget.org/packages/DemaConsulting.PartOfSpeech) | 0.1.0 | DEMA Consulting | Pure .NET part-of-speech (Universal POS) tagger from DEMA Consulting: tokenizer… |
| 2026-12-06 20:54:03 | [idunno.AtProto.AspNet.Spaces](https://www.nuget.org/packages/idunno.AtProto.AspNet.Spaces) | 9.0.0 | Barry Dorrans | ASP.NET Core hosting helpers for AT Protocol Spaces. |
| 2026-12-06 20:54:08 | [idunno.Bluesky.AspNet.Labeler](https://www.nuget.org/packages/idunno.Bluesky.AspNet.Labeler) | 9.0.0 | Barry Dorrans | ASP.NET Core hosting for AT Protocol label distribution, subscriptions and opti… |
| 2026-12-06 20:54:09 | [idunno.Bluesky.AspNet.Labeler.UI](https://www.nuget.org/packages/idunno.Bluesky.AspNet.Labeler.UI) | 9.0.0 | Barry Dorrans | Optional Xenon Razor Pages administration UI for standalone AT Protocol labeler… |
| 2026-12-06 20:54:11 | [idunno.Bluesky.Labeler](https://www.nuget.org/packages/idunno.Bluesky.Labeler) | 9.0.0 | Barry Dorrans | Core issuance, signing, administration and storage contracts for standalone AT… |
| 2026-12-06 20:54:12 | [idunno.Bluesky.Labeler.Agent](https://www.nuget.org/packages/idunno.Bluesky.Labeler.Agent) | 9.0.0 | Barry Dorrans | Remote labeler client for AT Protocol bots. |
| 2026-12-06 20:54:13 | [idunno.Bluesky.Labeler.MySQL](https://www.nuget.org/packages/idunno.Bluesky.Labeler.MySQL) | 9.0.0 | Barry Dorrans | MySQL persistence for standalone AT Protocol labelers. |
| 2026-12-06 20:54:13 | [idunno.Bluesky.Labeler.PostgreSQL](https://www.nuget.org/packages/idunno.Bluesky.Labeler.PostgreSQL) | 9.0.0 | Barry Dorrans | PostgreSQL persistence for standalone AT Protocol labelers. |
| 2026-12-06 20:54:14 | [idunno.Bluesky.Labeler.SQLite](https://www.nuget.org/packages/idunno.Bluesky.Labeler.SQLite) | 9.0.0 | Barry Dorrans | SQLite persistence for standalone AT Protocol labelers. |
| 2026-12-06 20:55:45 | [Eyeron.Dotnet](https://www.nuget.org/packages/Eyeron.Dotnet) | 0.0.2 | Julius de Blaaij | Package Description |
| 2026-12-06 20:56:27 | [FS.AspNetCore.ResponseWrapper.FluentValidation](https://www.nuget.org/packages/FS.AspNetCore.ResponseWrapper.FluentValidation) | 11.0.0 | Furkan SARIKAYA | FluentValidation integration for FS.AspNetCore.ResponseWrapper. options.MapFlue… |
| 2026-12-06 20:56:29 | [FS.AspNetCore.ResponseWrapper.OpenApi](https://www.nuget.org/packages/FS.AspNetCore.ResponseWrapper.OpenApi) | 11.0.0 | Furkan SARIKAYA | Microsoft.AspNetCore.OpenApi integration for FS.AspNetCore.ResponseWrapper. Ope… |
| 2026-12-06 21:01:58 | [Skywithin.Guppi](https://www.nuget.org/packages/Skywithin.Guppi) | 0.1.0 | Max Vagner | Claude Code skills that help you understand code, installed into a repository l… |
| 2026-12-06 21:06:15 | [NetJs.AngleSharp](https://www.nuget.org/packages/NetJs.AngleSharp) | 1.10.5 | AngleSharp | AngleSharp is the ultimate angle brackets parser library. It parses HTML5, CSS3… |
| 2026-12-06 21:12:44 | [SpotDowntime.Mcp](https://www.nuget.org/packages/SpotDowntime.Mcp) | 0.1.0 | Spot Downtime | See how your MCP server's tools behave for real users: calls, error rate and la… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
