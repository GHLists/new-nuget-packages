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

## Latest list — 2026-12-11 00:20 UTC

New packages created between 2026-12-10 23:18 UTC and 2026-12-11 00:20 UTC.

[Full CSV](data/new-nuget-packages-2026-12-11T00-20-06-076724Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-10 23:23:55 | [Akov.DataGenerator.Ai](https://www.nuget.org/packages/Akov.DataGenerator.Ai) | 3.0.0 | Oleksandr Kovanev | LLM-backed value pools for Akov.DataGenerator. A [llm:prompt] template placehol… |
| 2026-12-10 23:24:06 | [Akov.DataGenerator.Tool](https://www.nuget.org/packages/Akov.DataGenerator.Tool) | 3.0.0 | Oleksandr Kovanev | Command line tool and MCP server for Akov.DataGenerator. Generates deterministi… |
| 2026-12-10 23:42:35 | [AJDBLib.Core](https://www.nuget.org/packages/AJDBLib.Core) | 1.0.0 | AJDBLib.Core | A lightweight, SQL-first, provider-neutral ADO.NET micro-ORM. |
| 2026-12-10 23:42:37 | [AJDBLib.Core.DependencyInjection](https://www.nuget.org/packages/AJDBLib.Core.DependencyInjection) | 1.0.0 | AJDBLib.Core.DependencyInject… | Dependency injection registration for AJDBLib.Core. |
| 2026-12-10 23:42:38 | [AJDBLib.Core.MySql](https://www.nuget.org/packages/AJDBLib.Core.MySql) | 1.0.0 | AJDBLib.Core.MySql | Native MySQL bulk insert and dependency injection integration for AJDBLib.Core… |
| 2026-12-10 23:42:39 | [AJDBLib.Core.PostgreSql](https://www.nuget.org/packages/AJDBLib.Core.PostgreSql) | 1.0.0 | AJDBLib.Core.PostgreSql | Native PostgreSQL binary COPY and dependency injection integration for AJDBLib.… |
| 2026-12-10 23:42:40 | [AJDBLib.Core.SQLite](https://www.nuget.org/packages/AJDBLib.Core.SQLite) | 1.0.0 | AJDBLib.Core.SQLite | SQLite connection and dependency injection integration for AJDBLib.Core. |
| 2026-12-10 23:42:41 | [AJDBLib.Core.SqlServer](https://www.nuget.org/packages/AJDBLib.Core.SqlServer) | 1.0.0 | AJDBLib.Core.SqlServer | Native SQL Server bulk insert and dependency injection integration for AJDBLIB.… |
| 2026-12-10 23:42:42 | [AJDBLib.FileDB](https://www.nuget.org/packages/AJDBLib.FileDB) | 1.0.0 | AJDBLib.FileDB | Lightweight JSON and JSON Lines file storage for .NET applications. |
| 2026-12-10 23:46:03 | [Kuestenlogik.Bowire.Control](https://www.nuget.org/packages/Kuestenlogik.Bowire.Control) | 2.15.0 | Kuestenlogik | Bowire control panel — an on-screen stick and controls bound to method calls, w… |
| 2026-12-11 00:00:09 | [Universal.Operative.Sdk.Discrete.Inference](https://www.nuget.org/packages/Universal.Operative.Sdk.Discrete.Inference) | 1.0.0 | Andrew Ong | In-process GGUF model inference for Universal.Operative.Sdk.Discrete. |
| 2026-12-11 00:02:41 | [Shiny.Actors.Jobs](https://www.nuget.org/packages/Shiny.Actors.Jobs) | 1.0.0 | aritchie,ShinyLib | Fires Shiny.Actors reminders from a Shiny.Jobs background job, so they run when… |
| 2026-12-11 00:02:41 | [Shiny.Actors.HttpServer](https://www.nuget.org/packages/Shiny.Actors.HttpServer) | 1.0.0 | aritchie,ShinyLib | Call Shiny.Actors from another process or device - actors and streams served ov… |
| 2026-12-11 00:02:41 | [Shiny.Actors.Testing](https://www.nuget.org/packages/Shiny.Actors.Testing) | 1.0.0 | aritchie,ShinyLib | Test Shiny.Actors in one line: fake time, in-memory storage, recorded calls and… |
| 2026-12-11 00:02:42 | [Shiny.Actors](https://www.nuget.org/packages/Shiny.Actors) | 1.0.0 | aritchie,ShinyLib | A small, AOT-safe, Orleans-style virtual actor framework that runs anywhere .NE… |
| 2026-12-11 00:02:42 | [Shiny.Actors.Discovery](https://www.nuget.org/packages/Shiny.Actors.Discovery) | 1.0.0 | aritchie,ShinyLib | Find other devices serving Shiny.Actors on the local network over mDNS (Bonjour… |
| 2026-12-11 00:02:43 | [Shiny.Actors.Mesh](https://www.nuget.org/packages/Shiny.Actors.Mesh) | 1.0.0 | aritchie,ShinyLib | Call Shiny.Actors between nearby devices over Shiny.UniversalHubs - Bluetooth L… |
| 2026-12-11 00:02:43 | [Shiny.Actors.DocumentDb](https://www.nuget.org/packages/Shiny.Actors.DocumentDb) | 1.0.0 | aritchie,ShinyLib | Shiny.Actors state and reminders in Shiny.DocumentDb - SQLite on a device, or P… |
| 2026-12-11 00:02:43 | [Shiny.Actors.Notifications](https://www.nuget.org/packages/Shiny.Actors.Notifications) | 1.0.0 | aritchie,ShinyLib | Turns Shiny.Actors reminders into OS-scheduled local notifications (Shiny.Notif… |
| 2026-12-11 00:07:39 | [Patina.Annotations](https://www.nuget.org/packages/Patina.Annotations) | 1.0.0-rc001 | Tom Laird-McConnell | Ownership annotations for .NET ([Owned], [Owns], [Borrowed], [Releases], [OwnsW… |
| 2026-12-11 00:07:41 | [Patina.NET](https://www.nuget.org/packages/Patina.NET) | 1.0.0-rc001 | Tom Laird-McConnell | Compile-time ownership checking for .NET: Rust-style move and borrow rules for… |
| 2026-12-11 00:09:06 | [Anubinx.SDL3-CS](https://www.nuget.org/packages/Anubinx.SDL3-CS) | 2026.1210.1 | ppy Pty Ltd | Package Description |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
