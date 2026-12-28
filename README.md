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

## Latest list — 2026-12-28 22:19 UTC

New packages created between 2026-12-28 21:19 UTC and 2026-12-28 22:19 UTC.

[Full CSV](data/new-nuget-packages-2026-12-28T22-19-37-391631Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-28 21:20:29 | [Wolfe.Toolbox.CommandLine](https://www.nuget.org/packages/Wolfe.Toolbox.CommandLine) | 0.5.0 | Tom Wolfe | Provides extensions for System.CommandLine, including installing shell tab comp… |
| 2026-12-28 21:23:08 | [Larasharp.Database.Postgres](https://www.nuget.org/packages/Larasharp.Database.Postgres) | 0.5.0 | John Michael Manlupig | PostgreSQL database driver and migration dialect for Larasharp. |
| 2026-12-28 21:23:09 | [Larasharp.Mcp](https://www.nuget.org/packages/Larasharp.Mcp) | 0.5.0 | John Michael Manlupig | Model Context Protocol servers with typed tools, resources, and prompts over St… |
| 2026-12-28 21:23:09 | [Larasharp.Foundation.Generators](https://www.nuget.org/packages/Larasharp.Foundation.Generators) | 0.5.0 | John Michael Manlupig | Source generator that lists the service providers of the installed packages at… |
| 2026-12-28 21:23:11 | [Larasharp.Cache.Database](https://www.nuget.org/packages/Larasharp.Cache.Database) | 0.5.0 | John Michael Manlupig | Database cache driver for Larasharp. |
| 2026-12-28 21:23:12 | [Larasharp.Notifications.Database](https://www.nuget.org/packages/Larasharp.Notifications.Database) | 0.5.0 | John Michael Manlupig | Database notification store for Larasharp. |
| 2026-12-28 21:23:16 | [Larasharp.Queue.Database](https://www.nuget.org/packages/Larasharp.Queue.Database) | 0.5.0 | John Michael Manlupig | Database queue driver, atomic store, failed job store, and batch store for Lara… |
| 2026-12-28 21:23:18 | [Larasharp.Tenancy.Cells](https://www.nuget.org/packages/Larasharp.Tenancy.Cells) | 0.5.0 | John Michael Manlupig | Runs a Larasharp application as one of several cells that share a central datab… |
| 2026-12-28 21:23:22 | [Larasharp.Broadcasting.Pusher](https://www.nuget.org/packages/Larasharp.Broadcasting.Pusher) | 0.5.0 | John Michael Manlupig | Pusher and Reverb broadcast drivers over the Pusher HTTP API for Larasharp. |
| 2026-12-28 21:23:23 | [Larasharp.Broadcasting.Encryption](https://www.nuget.org/packages/Larasharp.Broadcasting.Encryption) | 0.5.0 | John Michael Manlupig | Payload encryption for private-encrypted broadcast channels, in the format of P… |
| 2026-12-28 21:23:23 | [Larasharp.Tenancy.Cells.Control](https://www.nuget.org/packages/Larasharp.Tenancy.Cells.Control) | 0.5.0 | John Michael Manlupig | Command line tools that create the cells of a Larasharp deployment and move ten… |
| 2026-12-28 21:23:24 | [Larasharp.Bootstrap](https://www.nuget.org/packages/Larasharp.Bootstrap) | 0.5.0 | John Michael Manlupig | Web and console hosts for Larasharp applications. |
| 2026-12-28 21:23:25 | [Larasharp.Hashing.Bcrypt](https://www.nuget.org/packages/Larasharp.Hashing.Bcrypt) | 0.5.0 | John Michael Manlupig | Bcrypt password hashing driver with PHP-compatible hashes for Larasharp. |
| 2026-12-28 21:23:26 | [Larasharp.Database.Sqlite](https://www.nuget.org/packages/Larasharp.Database.Sqlite) | 0.5.0 | John Michael Manlupig | SQLite database driver and migration dialect for Larasharp. |
| 2026-12-28 21:23:26 | [Larasharp.OAuth](https://www.nuget.org/packages/Larasharp.OAuth) | 0.5.0 | John Michael Manlupig | OAuth 2.1 authorization server, oauth guard, and scope checks for Larasharp. |
| 2026-12-28 21:23:28 | [Larasharp.Hashing.Argon2](https://www.nuget.org/packages/Larasharp.Hashing.Argon2) | 0.5.0 | John Michael Manlupig | Argon2i and Argon2id password hashing drivers for Larasharp. |
| 2026-12-28 21:23:29 | [Larasharp.Database.Translation](https://www.nuget.org/packages/Larasharp.Database.Translation) | 0.5.0 | John Michael Manlupig | PostgreSQL SQL migration and query translator for Larasharp. |
| 2026-12-28 21:23:31 | [Larasharp.Tenancy](https://www.nuget.org/packages/Larasharp.Tenancy) | 0.5.0 | John Michael Manlupig | One database per tenant, with isolated requests, jobs, cache, files, and comman… |
| 2026-12-28 21:23:31 | [Larasharp.Tenancy.Cells.Router](https://www.nuget.org/packages/Larasharp.Tenancy.Cells.Router) | 0.5.0 | John Michael Manlupig | Sends each request of a tenant to the cell that serves it. |
| 2026-12-28 21:25:32 | [MicaPDF.Pdf](https://www.nuget.org/packages/MicaPDF.Pdf) | 2027.1.0 | MicaPDF | Engine used by the MicaPDF package to read and edit existing PDF documents. It… |
| 2026-12-28 21:25:58 | [MicaPDF](https://www.nuget.org/packages/MicaPDF) | 2027.1.0 | MicaPDF | Generates PDF documents in C#: invoices, statements, reports, and contracts. Pr… |
| 2026-12-28 21:27:15 | [BrunoCPF.Waymark](https://www.nuget.org/packages/BrunoCPF.Waymark) | 0.1.0 | Bruno Fernandes | A quest, unlock and achievement system. Report what happened in your game, and… |
| 2026-12-28 21:27:15 | [BrunoCPF.Waymark.R3](https://www.nuget.org/packages/BrunoCPF.Waymark.R3) | 0.1.0 | Bruno Fernandes | R3 streams for Waymark, the quest, unlock and achievement system: observe facts… |
| 2026-12-28 21:33:37 | [Osfx.Agents.Testing](https://www.nuget.org/packages/Osfx.Agents.Testing) | 0.8.4-preview | iosama | Test kit for Microsoft Agent Framework agents: a scripted IChatClient and asser… |
| 2026-12-28 21:33:49 | [Osfx.Mcp.Contracts](https://www.nuget.org/packages/Osfx.Mcp.Contracts) | 0.8.4-preview | iosama | Osfx MCP client contracts: take another server's tools without referencing the… |
| 2026-12-28 21:50:03 | [Hits.Messaging](https://www.nuget.org/packages/Hits.Messaging) | 0.0.17 | XQ | 进程内强类型消息总线，支持通道隔离、同步与异步订阅、线程调度、最新值回放、请求响应及有界队列。 |
| 2026-12-28 21:50:12 | [Medrunner.Api.Sdk](https://www.nuget.org/packages/Medrunner.Api.Sdk) | 3.0.1 | Medrunner.Api.Sdk | Generated HTTP and SignalR clients for the Medrunner API. |
| 2026-12-28 21:58:11 | [Wolfe.Toolbox.Spectre](https://www.nuget.org/packages/Wolfe.Toolbox.Spectre) | 0.5.0 | Tom Wolfe | Provides helpers for Spectre.Console: consoles that behave when redirected, and… |
| 2026-12-28 22:06:13 | [ScreenOx](https://www.nuget.org/packages/ScreenOx) | 0.4.0 | Ruchir Chawdhry | Windows screenshot CLI and MCP server for passive window, desktop, taskbar and… |
| 2026-12-28 22:08:37 | [ScoutWall](https://www.nuget.org/packages/ScoutWall) | 1.2.1 | Blue Shift Technologies Inc. | Error recording, request auditing, and attacker blocking for .NET applications,… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
