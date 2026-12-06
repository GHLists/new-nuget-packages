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

## Latest list — 2026-12-06 22:21 UTC

New packages created between 2026-12-06 21:20 UTC and 2026-12-06 22:21 UTC.

[Full CSV](data/new-nuget-packages-2026-12-06T22-21-17-553754Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-06 21:25:03 | [Umbraco.Community.Merchello.AI](https://www.nuget.org/packages/Umbraco.Community.Merchello.AI) | 3.0.0 | Lee Messenger | Native Umbraco.AI integration for Merchello ecommerce on Umbraco v17+. Provides… |
| 2026-12-06 21:25:11 | [ProjectKiid.Mcp.Core](https://www.nuget.org/packages/ProjectKiid.Mcp.Core) | 1.1.2 | ProjectKiid | ProjectKiid MCP runtime core: domain primitives, deterministic intent/risk poli… |
| 2026-12-06 21:25:13 | [ProjectKiid.Mcp.Hosting](https://www.nuget.org/packages/ProjectKiid.Mcp.Hosting) | 1.1.2 | ProjectKiid | ProjectKiid MCP hosting: the MCP tool base, built-in tools (time, intent, catal… |
| 2026-12-06 21:25:15 | [ProjectKiid.Mcp.Infrastructure](https://www.nuget.org/packages/ProjectKiid.Mcp.Infrastructure) | 1.1.2 | ProjectKiid | ProjectKiid MCP infrastructure: PostgreSQL audit store (EF Core + Npgsql) and t… |
| 2026-12-06 21:25:17 | [ProjectKiid.Mcp.Runtime](https://www.nuget.org/packages/ProjectKiid.Mcp.Runtime) | 1.1.2 | ProjectKiid | ProjectKiid MCP runtime: the audited tool dispatcher, deterministic intent clas… |
| 2026-12-06 21:34:06 | [ProjectKiid.McpForge](https://www.nuget.org/packages/ProjectKiid.McpForge) | 1.0.0 | ProjectKiid | Turns any OpenAPI document into a production-ready ASP.NET Core MCP server (Cle… |
| 2026-12-06 21:41:40 | [NetJs.DynamicExpresso.Core](https://www.nuget.org/packages/NetJs.DynamicExpresso.Core) | 0.0.1 | Davide Icardi | C# expression interpreter/evaluator |
| 2026-12-06 21:41:47 | [NetJs.ReverseMarkdown](https://www.nuget.org/packages/NetJs.ReverseMarkdown) | 6.2.1 | Babu Annamalai | ReverseMarkdown is a Html to Markdown converter library in c# |
| 2026-12-06 21:42:31 | [ParakeetRuntime.Net.Testing](https://www.nuget.org/packages/ParakeetRuntime.Net.Testing) | 0.6.0 | Krzysztof Kołodziejczak | Fakes of ParakeetRuntime.Net's speech model, speech engine and microphone, for… |
| 2026-12-06 21:42:37 | [Kebechet.Maui.CredentialManager](https://www.nuget.org/packages/Kebechet.Maui.CredentialManager) | 1.0.0 | Kebechet | Cross-platform .NET MAUI library for unified credential management on Android a… |
| 2026-12-06 21:49:59 | [Cyberzone.Mirea.Schedule.Contracts](https://www.nuget.org/packages/Cyberzone.Mirea.Schedule.Contracts) | 1.0.0 | saph1s | gRPC contracts and clients for Cyberzone MIREA Schedule. |
| 2026-12-06 21:56:00 | [CorrectHooks](https://www.nuget.org/packages/CorrectHooks) | 0.3.0 | Phillip Diffley | Asymmetric signing, verification, and key management for webhooks |
| 2026-12-06 22:00:06 | [NetJs.HtmlAgilityPack](https://www.nuget.org/packages/NetJs.HtmlAgilityPack) | 1.13.1 | ZZZ Projects Inc. | Package Description |
| 2026-12-06 22:04:38 | [Abstractions.Integrations.Domeneshop.Cli](https://www.nuget.org/packages/Abstractions.Integrations.Domeneshop.Cli) | 2.0.0 | Abstractions AS | A .NET tool for the DNS of domene.shop: lists the domains and records of an acc… |
| 2026-12-06 22:09:35 | [TypeAccessorLib](https://www.nuget.org/packages/TypeAccessorLib) | 1.0.0 | kthe | Cached runtime access to public properties and fields. |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
