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

## Latest list — 2026-12-28 04:19 UTC

New packages created between 2026-12-28 03:21 UTC and 2026-12-28 04:19 UTC.

[Full CSV](data/new-nuget-packages-2026-12-28T04-19-37-35443Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-28 03:22:25 | [Kimlik.Licensing](https://www.nuget.org/packages/Kimlik.Licensing) | 0.10.0 | TradeWize | Licenses for .NET apps that customers install: activates a Kimlik license key o… |
| 2026-12-28 03:25:13 | [Sidub.Platform.Credentials](https://www.nuget.org/packages/Sidub.Platform.Credentials) | 2.8.2 | Sidub Inc. | The credentials the platform presents to the services it calls, and the credent… |
| 2026-12-28 03:25:15 | [Sidub.Platform.Credentials.Azure](https://www.nuget.org/packages/Sidub.Platform.Credentials.Azure) | 2.8.2 | Sidub Inc. | Microsoft Entra credentials for service, user and web tokens, and the one token… |
| 2026-12-28 03:25:27 | [Sidub.Platform.Messaging.SignalR.IsolatedFunction](https://www.nuget.org/packages/Sidub.Platform.Messaging.SignalR.IsolatedFunction) | 2.8.2 | Sidub Inc. | Serverless SignalR hub for Azure Functions, with negotiate, claim-scoped groups… |
| 2026-12-28 03:25:30 | [Sidub.Platform.Messaging.StorageQueue.IsolatedFunction](https://www.nuget.org/packages/Sidub.Platform.Messaging.StorageQueue.IsolatedFunction) | 2.8.2 | Sidub Inc. | Drains storage queue channels from Azure Functions queue triggers, so a host sc… |
| 2026-12-28 03:26:02 | [NucleusDB.Data](https://www.nuget.org/packages/NucleusDB.Data) | 0.1.0 | Dávid Sárosi | The ADO.NET driver for nucleus, the database: its own protocol, async throughou… |
| 2026-12-28 03:58:26 | [NekoLib.Http.AspNetCore](https://www.nuget.org/packages/NekoLib.Http.AspNetCore) | 3.1.0 | Rafael Sakamoto | Host typed HTTP routes and server-sent events with ASP.NET Core. |
| 2026-12-28 03:58:28 | [NekoLib.Http.Contracts](https://www.nuget.org/packages/NekoLib.Http.Contracts) | 3.1.0 | Rafael Sakamoto | Share explicit HTTP routes and typed request bindings between clients and serve… |
| 2026-12-28 03:58:34 | [NekoLib.Mcp.AspNetCore](https://www.nuget.org/packages/NekoLib.Mcp.AspNetCore) | 3.1.0 | Rafael Sakamoto | Host NekoLib tools over Streamable HTTP with request authentication and per-too… |
| 2026-12-28 03:58:35 | [NekoLib.Mcp.Generators](https://www.nuget.org/packages/NekoLib.Mcp.Generators) | 3.1.0 | Rafael Sakamoto | Opt-in C# catalog of marked MCP tool methods in the compiling assembly. |
| 2026-12-28 03:58:39 | [Armada.Core](https://www.nuget.org/packages/Armada.Core) | 2.0.0 | jchristn | Core models, database, and services for Armada multi-agent orchestration |
| 2026-12-28 03:58:41 | [Armada.Client](https://www.nuget.org/packages/Armada.Client) | 2.0.0 | jchristn | Typed .NET client for the Armada REST API and WebSocket, mirroring the web dash… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
