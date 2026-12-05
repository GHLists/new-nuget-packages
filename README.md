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

## Latest list — 2026-12-05 02:18 UTC

New packages created between 2026-12-05 01:20 UTC and 2026-12-05 02:18 UTC.

[Full CSV](data/new-nuget-packages-2026-12-05T02-18-50-825946Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-05 01:37:18 | [Bevel.StructuredData](https://www.nuget.org/packages/Bevel.StructuredData) | 0.8.0 | Khalid Abuhakmeh | Opt-in schema.org JSON-LD structured data for Bevel: XSS-safe script output and… |
| 2026-12-05 01:37:19 | [Bevel.Images](https://www.nuget.org/packages/Bevel.Images) | 0.8.0 | Khalid Abuhakmeh | Opt-in build-time image optimization for Bevel: responsive WebP variants for Be… |
| 2026-12-05 01:37:20 | [Bevel.Pagefind](https://www.nuget.org/packages/Bevel.Pagefind) | 0.8.0 | Khalid Abuhakmeh | Opt-in Pagefind search index for Bevel: runs a pinned, checksum-verified Pagefi… |
| 2026-12-05 01:52:10 | [Avonic](https://www.nuget.org/packages/Avonic) | 0.0.1-alpha | William Cossey | Faithful recreation of Ionic Framework components for AvaloniaUI. Not affiliate… |
| 2026-12-05 01:53:13 | [Avonic.Components](https://www.nuget.org/packages/Avonic.Components) | 0.0.1-alpha | William Cossey | Avonic controls: behaviour, properties, events and structure only — no visual o… |
| 2026-12-05 01:53:46 | [Avonic.Themes](https://www.nuget.org/packages/Avonic.Themes) | 0.0.1-alpha | William Cossey | Default theme for Avonic.Components: a recreation of Ionic's Material Design mo… |
| 2026-12-05 01:54:23 | [Avonic.Fonts.Roboto](https://www.nuget.org/packages/Avonic.Fonts.Roboto) | 0.0.1-alpha | William Cossey | Roboto 3.015 (googlefonts/roboto-3-classic, static, unhinted) at 400, 500 and 7… |
| 2026-12-05 01:54:34 | [Novolis.Transports.Tcp.Cryptography](https://www.nuget.org/packages/Novolis.Transports.Tcp.Cryptography) | 2027.0.1.89 | Novolis | Legacy AES-CBC payload helper for the Novolis TCP client and server. Not for ne… |
| 2026-12-05 01:55:38 | [Cronlyn](https://www.nuget.org/packages/Cronlyn) | 0.1.0 | Atypical Consulting | Cronlyn: an AI-first job scheduler for .NET. Core scheduler, source generator,… |
| 2026-12-05 01:55:41 | [Cronlyn.Workflows](https://www.nuget.org/packages/Cronlyn.Workflows) | 0.1.0 | Atypical Consulting | Cronlyn durable workflows: persisted steps that resume after a crash without re… |
| 2026-12-05 01:55:43 | [Cronlyn.Templates](https://www.nuget.org/packages/Cronlyn.Templates) | 0.1.0 | Atypical Consulting | Templates for Cronlyn: dotnet new cronlyn-worker (a worker with a sample job, y… |
| 2026-12-05 01:55:46 | [Cronlyn.AI](https://www.nuget.org/packages/Cronlyn.AI) | 0.1.0 | Atypical Consulting | Cronlyn LLM jobs through Microsoft.Extensions.AI: structured output, token budg… |
| 2026-12-05 01:55:50 | [Cronlyn.Dashboard](https://www.nuget.org/packages/Cronlyn.Dashboard) | 0.1.0 | Atypical Consulting | Cronlyn real-time Blazor dashboard, open source: operators see every job, retry… |
| 2026-12-05 01:55:54 | [Cronlyn.Mcp](https://www.nuget.org/packages/Cronlyn.Mcp) | 0.1.0 | Atypical Consulting | Cronlyn MCP server: AI agents list, schedule, retry and diagnose jobs, with per… |
| 2026-12-05 01:55:58 | [Cronlyn.EntityFrameworkCore](https://www.nuget.org/packages/Cronlyn.EntityFrameworkCore) | 0.1.0 | Atypical Consulting | Cronlyn storage in your EF Core DbContext: PostgreSQL, SQL Server, SQLite, MySQ… |
| 2026-12-05 01:56:01 | [Cronlyn.Redis](https://www.nuget.org/packages/Cronlyn.Redis) | 0.1.0 | Atypical Consulting | Cronlyn job storage in Redis, through StackExchange.Redis. |
| 2026-12-05 01:56:04 | [Cronlyn.Aspire.Hosting](https://www.nuget.org/packages/Cronlyn.Aspire.Hosting) | 0.1.0 | Atypical Consulting | Aspire hosting integration for Cronlyn: links the Cronlyn dashboard of a projec… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
