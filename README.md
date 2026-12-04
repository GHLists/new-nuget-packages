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

## Latest list — 2026-12-04 23:19 UTC

New packages created between 2026-12-04 22:21 UTC and 2026-12-04 23:19 UTC.

[Full CSV](data/new-nuget-packages-2026-12-04T23-19-21-652062Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-04 22:46:17 | [Besitos](https://www.nuget.org/packages/Besitos) | 1.0.0-pre | hallojoe | Contracts for durable background commands and queue providers. |
| 2026-12-04 22:46:21 | [Besitos.Console](https://www.nuget.org/packages/Besitos.Console) | 1.0.0-pre | hallojoe | Browser console assets for Besitos queue administration. |
| 2026-12-04 22:46:26 | [Besitos.Delivery](https://www.nuget.org/packages/Besitos.Delivery) | 1.0.0-pre | hallojoe | Polling and lease management for Besitos delivery sessions. |
| 2026-12-04 22:46:30 | [Besitos.AzureStorage](https://www.nuget.org/packages/Besitos.AzureStorage) | 1.0.0-pre | hallojoe | Azure Storage Queues provider for Besitos. |
| 2026-12-04 22:46:35 | [Besitos.Storage](https://www.nuget.org/packages/Besitos.Storage) | 1.0.0-pre | hallojoe | Shared relational queue storage for Besitos. |
| 2026-12-04 22:46:40 | [Besitos.Worker](https://www.nuget.org/packages/Besitos.Worker) | 1.0.0-pre | hallojoe | Background command execution and worker registration for Besitos. |
| 2026-12-04 22:46:46 | [Besitos.Postgres](https://www.nuget.org/packages/Besitos.Postgres) | 1.0.0-pre | hallojoe | PostgreSQL provider for Besitos. |
| 2026-12-04 22:46:50 | [Besitos.Sqlite](https://www.nuget.org/packages/Besitos.Sqlite) | 1.0.0-pre | hallojoe | SQLite provider for Besitos. |
| 2026-12-04 22:46:55 | [Besitos.SqlServer](https://www.nuget.org/packages/Besitos.SqlServer) | 1.0.0-pre | hallojoe | SQL Server provider for Besitos. |
| 2026-12-04 22:47:00 | [Besitos.Administration](https://www.nuget.org/packages/Besitos.Administration) | 1.0.0-pre | hallojoe | Administration services and HTTP endpoints for Besitos queues. |
| 2026-12-04 22:47:06 | [Besitos.Email](https://www.nuget.org/packages/Besitos.Email) | 1.0.0-pre | hallojoe | Email command handlers for Besitos. |
| 2026-12-04 22:51:42 | [Novolis.Xsd.Peppol](https://www.nuget.org/packages/Novolis.Xsd.Peppol) | 2027.0.1.31 | Novolis | Peppol envelope (SBDH) types, wrap/unwrap helpers, and process identifier const… |
| 2026-12-04 22:55:49 | [Vitreous.Agents](https://www.nuget.org/packages/Vitreous.Agents) | 1.0.0 | DomDuva | Agent tools for Vitreous, the source-generated mediator for .NET: commands and… |
| 2026-12-04 22:55:50 | [Vitreous.Agents.Mcp](https://www.nuget.org/packages/Vitreous.Agents.Mcp) | 1.0.0 | DomDuva | Serves Vitreous agent tools over the Model Context Protocol: commands and queri… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
