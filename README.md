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

## Latest list — 2026-12-17 12:20 UTC

New packages created between 2026-12-17 11:20 UTC and 2026-12-17 12:20 UTC.

[Full CSV](data/new-nuget-packages-2026-12-17T12-20-15-341377Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-17 11:44:27 | [RefinedString.Swashbuckle](https://www.nuget.org/packages/RefinedString.Swashbuckle) | 0.1.0 | Qluxzz | Documents RefinedString types in Swashbuckle OpenAPI schemas as the strings the… |
| 2026-12-17 11:44:28 | [RefinedString.EntityFrameworkCore](https://www.nuget.org/packages/RefinedString.EntityFrameworkCore) | 0.1.0 | Qluxzz | Stores RefinedString types in Entity Framework Core as the plain strings they h… |
| 2026-12-17 11:44:29 | [RefinedString](https://www.nuget.org/packages/RefinedString) | 0.1.0 | Qluxzz | Refined string types for .NET: a string type that only holds values meeting its… |
| 2026-12-17 11:44:29 | [Kayo.MediaExport.Core](https://www.nuget.org/packages/Kayo.MediaExport.Core) | 13.0.0 | Kayo Digital | Core logic for Kayo.MediaExport: finds the media in use on an Umbraco site and… |
| 2026-12-17 11:44:30 | [Kayo.MediaExport](https://www.nuget.org/packages/Kayo.MediaExport) | 13.0.0 | Kayo Digital | Umbraco 13 backoffice dashboard for downloading the media that is in use on the… |
| 2026-12-17 11:47:26 | [Vane.NET](https://www.nuget.org/packages/Vane.NET) | 1.0.0 | wangqingsong | 纯托管 .NET 网络内核：TCP/UDS/NamedPipe/InProcess/HTTP/WebSocket/QUIC/UDP 八种介质，统一 Host/… |
| 2026-12-17 11:48:19 | [Vane.Net.Hosting.AspNetCore](https://www.nuget.org/packages/Vane.Net.Hosting.AspNetCore) | 1.0.0 | wangqingsong | 把 Vane.NET 的 Host 作为 IHostedService 接入 ASP.NET Core / Generic Host：同进程并跑、共享 DI… |
| 2026-12-17 11:49:34 | [Vane.Net.Mcp](https://www.nuget.org/packages/Vane.Net.Mcp) | 1.0.0 | wangqingsong | Model Context Protocol（MCP）2025-11-25 legacy 服务端协议包：严格 JSON-RPC 2.0、initialize… |
| 2026-12-17 11:52:17 | [KitStack.Keycloak.AspNetCore](https://www.nuget.org/packages/KitStack.Keycloak.AspNetCore) | 0.1.0 | hanadi2024 | ASP.NET Core integration for KitStack.Keycloak, on top of NETCore.Keycloak's Ad… |
| 2026-12-17 11:52:18 | [KitStack.Keycloak](https://www.nuget.org/packages/KitStack.Keycloak) | 0.1.0 | hanadi2024 | Keycloak services for .NET built on NETCore.Keycloak (Keycloak.NETCore.Client):… |
| 2026-12-17 11:52:19 | [KitStack.Keycloak.Abstractions](https://www.nuget.org/packages/KitStack.Keycloak.Abstractions) | 0.1.0 | hanadi2024 | Settings, service interfaces, models and the KitKeycloakException error model o… |
| 2026-12-17 11:52:41 | [LuminaUI.Video.Browser](https://www.nuget.org/packages/LuminaUI.Video.Browser) | 0.8.1 | LuminaUI Contributors | Browser WebAssembly HTML5 video + WebGL2 backend for LuminaUI.Video. |
| 2026-12-17 12:03:24 | [BB84.Eventing](https://www.nuget.org/packages/BB84.Eventing) | 1.0.26351.723 | BoBoBaSs84 | A small, thread-safe, in-process publish/subscribe event service for .NET with… |
| 2026-12-17 12:10:15 | [Lukdrasil.Outcome.AspNetCore](https://www.nuget.org/packages/Lukdrasil.Outcome.AspNetCore) | 0.1.0 | Lukáš Drábek | Answers minimal API endpoints with the results of Lukdrasil.Outcome: the value,… |
| 2026-12-17 12:10:52 | [PaymentProviders.Api.Recurly](https://www.nuget.org/packages/PaymentProviders.Api.Recurly) | 1.0.0 | Roman Lytvyn | .NET client for the Recurly V3 API |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
