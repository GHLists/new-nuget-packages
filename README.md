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

## Latest list — 2026-12-29 03:20 UTC

New packages created between 2026-12-29 02:18 UTC and 2026-12-29 03:20 UTC.

[Full CSV](data/new-nuget-packages-2026-12-29T03-20-02-766554Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-29 02:23:47 | [DotSeal.AspNetCore.SignalR.PostgreSQL](https://www.nuget.org/packages/DotSeal.AspNetCore.SignalR.PostgreSQL) | 0.1.0 | DotSeal | Provides scale-out support for ASP.NET Core SignalR using PostgreSQL LISTEN/NOT… |
| 2026-12-29 02:36:49 | [Provide.Telemetry.AspNetCore](https://www.nuget.org/packages/Provide.Telemetry.AspNetCore) | 0.13.0 | provide.io | ASP.NET Core request tracing and HTTP duration metrics for Provide.Telemetry. |
| 2026-12-29 02:44:29 | [Wolfgang.AuditTrail.AspNetCore](https://www.nuget.org/packages/Wolfgang.AuditTrail.AspNetCore) | 0.6.0 | Chris Wolfgang | ASP.NET Core user provider for Wolfgang.AuditTrail. Records the user signed in… |
| 2026-12-29 02:44:37 | [Universal.Operative.Sdk.Remoting](https://www.nuget.org/packages/Universal.Operative.Sdk.Remoting) | 1.1.0 | Andrew Ong | Transport-neutral contracts and hosting for the Operative remote protocol. |
| 2026-12-29 02:44:48 | [Universal.Operative.Sdk.Remoting.AspNetCore](https://www.nuget.org/packages/Universal.Operative.Sdk.Remoting.AspNetCore) | 1.1.0 | Andrew Ong | ASP.NET Core HTTP and SSE endpoints for Operative remoting. |
| 2026-12-29 02:44:59 | [Universal.Operative.Sdk.Remoting.Tools](https://www.nuget.org/packages/Universal.Operative.Sdk.Remoting.Tools) | 1.1.0 | Andrew Ong | SDK tool proxies and client-owned tool hosting for Operative remoting. |
| 2026-12-29 02:49:05 | [Wslc.Testcontainers.Modules.AzureServiceBus](https://www.nuget.org/packages/Wslc.Testcontainers.Modules.AzureServiceBus) | 0.11.0 | Nick Nadolski | Azure Service Bus emulator module for Wslc.Testcontainers, with a managed SQL S… |
| 2026-12-29 02:53:41 | [NetPowerON.Network.Abstractions](https://www.nuget.org/packages/NetPowerON.Network.Abstractions) | 0.0.0.9 | Darren King | Package Description |
| 2026-12-29 02:57:51 | [Muonroi.Pdf.Fonts.NotoArabic](https://www.nuget.org/packages/Muonroi.Pdf.Fonts.NotoArabic) | 1.0.0 | Le Anh Phi | Optional Noto Naskh Arabic Regular/Bold embedded font pack (SIL OFL-1.1) and IF… |
| 2026-12-29 02:57:52 | [Muonroi.Pdf.Fonts.NotoEmoji](https://www.nuget.org/packages/Muonroi.Pdf.Fonts.NotoEmoji) | 1.0.0 | Le Anh Phi | Optional Noto Emoji (monochrome) Regular/Bold embedded font pack (SIL OFL-1.1)… |
| 2026-12-29 02:57:54 | [Muonroi.Pdf.Fonts.Liberation](https://www.nuget.org/packages/Muonroi.Pdf.Fonts.Liberation) | 1.0.0 | Le Anh Phi | Optional Liberation Sans, Serif, and Mono embedded font pack (SIL OFL-1.1) and… |
| 2026-12-29 02:58:01 | [Muonroi.Pdf.Extensions.Muonroi](https://www.nuget.org/packages/Muonroi.Pdf.Extensions.Muonroi) | 1.0.0 | Le Anh Phi | Thin Muonroi ecosystem bridge for Muonroi.Pdf: wires Muonroi.Logging, ITenantCo… |
| 2026-12-29 02:58:05 | [Muonroi.Pdf.Fonts.NotoCjk](https://www.nuget.org/packages/Muonroi.Pdf.Fonts.NotoCjk) | 1.0.0 | Le Anh Phi | Optional Noto Sans SC Regular/Bold embedded font pack (SIL OFL-1.1, ~21 MB) and… |
| 2026-12-29 03:04:05 | [GeWuYou.GFramework.Godot.Testing](https://www.nuget.org/packages/GeWuYou.GFramework.Godot.Testing) | 4.1.0 | gewuyou | Headless scene-stepping, input simulation, and deterministic acceptance test ha… |
| 2026-12-29 03:08:07 | [Okisioli.Internals.Git](https://www.nuget.org/packages/Okisioli.Internals.Git) | 0.1.0 | Okisioli.Internals.Git | Local Git discovery and queries maintained for Buildup and related tools. |
| 2026-12-29 03:12:25 | [WASU.Plugin.MCP.DNC](https://www.nuget.org/packages/WASU.Plugin.MCP.DNC) | 26.1229.11 | WASU.Plugin.MCP.DNC | Package Description |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
