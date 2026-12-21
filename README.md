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

## Latest list — 2026-12-21 00:19 UTC

New packages created between 2026-12-20 23:20 UTC and 2026-12-21 00:19 UTC.

[Full CSV](data/new-nuget-packages-2026-12-21T00-19-21-126134Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-20 23:24:59 | [B4n1.Server](https://www.nuget.org/packages/B4n1.Server) | 0.1.0 | B4N1 | b4n1-server SDK: HTTP client and process control for an application served by b… |
| 2026-12-20 23:29:20 | [Aml.Editor.Plugin.Viewer3D](https://www.nuget.org/packages/Aml.Editor.Plugin.Viewer3D) | 0.3.0 | Hamied Nabizada | AutomationML Editor plugin that shows the open document with its COLLADA geomet… |
| 2026-12-20 23:29:43 | [NoP77svk.Linq.Analytics](https://www.nuget.org/packages/NoP77svk.Linq.Analytics) | 2026.12.3 | Peter Hraško | Package Description |
| 2026-12-20 23:37:07 | [Franz.Common.DynamoDB](https://www.nuget.org/packages/Franz.Common.DynamoDB) | 3.1.0 | Bernardo Estacio Abreu | Shared utility library for the Franz Framework. |
| 2026-12-20 23:37:08 | [Franz.Common.DynamoDB.Generators](https://www.nuget.org/packages/Franz.Common.DynamoDB.Generators) | 3.1.0 | Bernardo Estacio Abreu | Roslyn incremental source generator for compile-time, strongly typed DynamoDB d… |
| 2026-12-20 23:37:35 | [Franz.Common.Messaging.AzureCosmosDB](https://www.nuget.org/packages/Franz.Common.Messaging.AzureCosmosDB) | 3.1.0 | Bernardo Estacio Abreu | Shared utility library for the Franz Framework. |
| 2026-12-20 23:37:47 | [Franz.Common.Messaging.MongoDB](https://www.nuget.org/packages/Franz.Common.Messaging.MongoDB) | 3.1.0 | Bernardo Estacio Abreu | Shared utility library for the Franz Framework. |
| 2026-12-20 23:46:07 | [Tasselli.Webhooks.AspNetCore](https://www.nuget.org/packages/Tasselli.Webhooks.AspNetCore) | 0.37.0 | fabricators | Optional ASP.NET Core routes for tenants to manage their outbound webhook subsc… |
| 2026-12-20 23:46:09 | [Tasselli.Search.AspNetCore](https://www.nuget.org/packages/Tasselli.Search.AspNetCore) | 0.37.0 | fabricators | Optional ASP.NET Core routes for Tasselli search and usage memory. |
| 2026-12-20 23:46:13 | [Tasselli.Webhooks.EntityFrameworkCore](https://www.nuget.org/packages/Tasselli.Webhooks.EntityFrameworkCore) | 0.37.0 | fabricators | EF Core storage for outbound webhooks: outbox tables, writer and publisher, fan… |
| 2026-12-20 23:46:17 | [Tasselli.Webhooks](https://www.nuget.org/packages/Tasselli.Webhooks) | 0.37.0 | fabricators | Outbound webhooks: event types, options, subscription management, access and ob… |
| 2026-12-20 23:52:58 | [KnOwl.WebUI.Shell](https://www.nuget.org/packages/KnOwl.WebUI.Shell) | 2.5.0 | Elysium Coding | Shared Zoorce presentation integration for KnOwl UI hosts. |
| 2026-12-20 23:59:15 | [Spork.Run](https://www.nuget.org/packages/Spork.Run) | 0.3.0 | Spork | Official .NET SDK for the Spork API (spork.run): screenshots, HTML to PDF, URL… |
| 2026-12-21 00:00:58 | [EQXMedia.System.Drawing.Skia](https://www.nuget.org/packages/EQXMedia.System.Drawing.Skia) | 1.0.0 | Jarno Kamminga | A fast, cross-platform, binary-compatible drop-in replacement for System.Drawin… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
