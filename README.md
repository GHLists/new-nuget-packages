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

## Latest list — 2026-12-29 00:18 UTC

New packages created between 2026-12-28 23:19 UTC and 2026-12-29 00:18 UTC.

[Full CSV](data/new-nuget-packages-2026-12-29T00-18-52-919287Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-28 23:21:48 | [Enfilade.Account](https://www.nuget.org/packages/Enfilade.Account) | 0.3.7 | Echways | Composable Enfilade components for customer profiles, subscriptions, payments a… |
| 2026-12-28 23:24:07 | [Hmz.Core.Caching.Redis](https://www.nuget.org/packages/Hmz.Core.Caching.Redis) | 0.1.0 | Hmz | Valkey/Redis-backed distributed infrastructure primitives for Hmz services: sha… |
| 2026-12-28 23:24:20 | [Hmz.Core.Realtime.Redis](https://www.nuget.org/packages/Hmz.Core.Realtime.Redis) | 0.1.0 | Hmz | Valkey/Redis multi-instance adapter for Hmz.Core.Realtime: Pub/Sub and Sharded… |
| 2026-12-28 23:24:21 | [Hmz.Core.Chat.Redis](https://www.nuget.org/packages/Hmz.Core.Chat.Redis) | 0.1.0 | Hmz | Valkey/Redis Streams multi-replica turn catch-up buffer for Hmz.Core.Chat: clus… |
| 2026-12-28 23:24:23 | [Hmz.Core.Ai.Redis](https://www.nuget.org/packages/Hmz.Core.Ai.Redis) | 0.1.0 | Hmz | Valkey/Redis-backed distributed per-tenant AI quota limiter (IAiTenantQuotaLimi… |
| 2026-12-28 23:32:45 | [EricksonLopez.Security.Mediator](https://www.nuget.org/packages/EricksonLopez.Security.Mediator) | 2.0.0 | Erickson Lopez | Zero-Trust multi-plane CQRS authorization pipeline behaviors, NIST SP 800-63B A… |
| 2026-12-28 23:32:48 | [EricksonLopez.Security.ZeroTrust.PostgreSql](https://www.nuget.org/packages/EricksonLopez.Security.ZeroTrust.PostgreSql) | 2.0.0 | Erickson Lopez | PostgreSQL-backed durable token and principal revocation store for EricksonLope… |
| 2026-12-28 23:39:32 | [Lazurra.MiniEndpoints](https://www.nuget.org/packages/Lazurra.MiniEndpoints) | 0.1.0 | Lazurra | Finds and maps minimal-API endpoint classes and SignalR hubs in ASP.NET Core. |
| 2026-12-28 23:39:32 | [Lazurra.Templates](https://www.nuget.org/packages/Lazurra.Templates) | 0.1.0 | Lazurra | Project templates for Lazurra client apps. |
| 2026-12-28 23:39:33 | [Lazurra.AutoRegistration](https://www.nuget.org/packages/Lazurra.AutoRegistration) | 0.1.0 | Lazurra | Registers services in the dependency injection container from an attribute on t… |
| 2026-12-28 23:39:33 | [Lazurra.Snapshots](https://www.nuget.org/packages/Lazurra.Snapshots) | 0.1.0 | Lazurra | JSON snapshot assertions for xUnit v3, with support for HTTP responses and mini… |
| 2026-12-28 23:39:34 | [Lazurra.UnitOfWork](https://www.nuget.org/packages/Lazurra.UnitOfWork) | 0.1.0 | Lazurra | One EF Core transaction per request for ASP.NET Core minimal-API endpoints and… |
| 2026-12-28 23:57:00 | [FSharp.Graphics.Host.Window](https://www.nuget.org/packages/FSharp.Graphics.Host.Window) | 0.2.5-preview | The fsharp-wasm contributors | The native window of a desktop application (.NET only): Silk.NET and GLFW with… |
| 2026-12-28 23:57:06 | [FSharp.Graphics.Figures](https://www.nuget.org/packages/FSharp.Graphics.Figures) | 0.2.5-preview | The fsharp-wasm contributors | Graphs (force, tree, radial, layered, arc, matrix, chord, sankey), hierarchies,… |
| 2026-12-28 23:57:08 | [FSharp.Graphics.Host.Skia](https://www.nuget.org/packages/FSharp.Graphics.Host.Skia) | 0.2.5-preview | The fsharp-wasm contributors | A Skia backend for the desktop hosts of FSharp.Graphics (.NET only). The applic… |
| 2026-12-28 23:57:09 | [FSharp.Graphics.World](https://www.nuget.org/packages/FSharp.Graphics.World) | 0.2.5-preview | The fsharp-wasm contributors | The countries of the world (Natural Earth, 1:110m) for the maps of FSharp.Graph… |
| 2026-12-28 23:57:17 | [ScreenOx.win-x64](https://www.nuget.org/packages/ScreenOx.win-x64) | 0.5.0 | Ruchir Chawdhry | Windows screenshot CLI and MCP server for passive window, desktop, taskbar and… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
