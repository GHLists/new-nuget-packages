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

## Latest list — 2026-12-22 03:22 UTC

New packages created between 2026-12-22 02:20 UTC and 2026-12-22 03:22 UTC.

[Full CSV](data/new-nuget-packages-2026-12-22T03-22-13-463633Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-22 02:27:07 | [BizFlow.Schedules.Interval](https://www.nuget.org/packages/BizFlow.Schedules.Interval) | 1.0.3-beta | Denis R. (RDA83) | Task pipeline management system for .NET |
| 2026-12-22 02:27:17 | [BizFlow.Schedules.Cron](https://www.nuget.org/packages/BizFlow.Schedules.Cron) | 1.0.3-beta | Denis R. (RDA83) | Task pipeline management system for .NET |
| 2026-12-22 02:29:24 | [BetterRulesEngine](https://www.nuget.org/packages/BetterRulesEngine) | 0.1.0 | BetterRulesEngine contributors | A fast, developer-friendly rules engine that runs existing microsoft/RulesEngin… |
| 2026-12-22 02:38:06 | [ExPivot.Xlsx](https://www.nuget.org/packages/ExPivot.Xlsx) | 0.6.0 | AkiraMisawa | ExPivot's .xlsx output: the report a Pivot Layout makes of a report source's da… |
| 2026-12-22 02:43:01 | [SipeSistemas.Fiscal.Hosting](https://www.nuget.org/packages/SipeSistemas.Fiscal.Hosting) | 1.17.0 | Sipe Sistemas | Rotinas periódicas do SipeSistemas.Fiscal como hosted services: distribuição DF… |
| 2026-12-22 02:47:24 | [Kerberos.FEClient](https://www.nuget.org/packages/Kerberos.FEClient) | 4.0.0 | Kerberos S.A. | Cliente .NET de la API V1 de FE4 (facturación electrónica ARCA): los tipos del… |
| 2026-12-22 02:52:45 | [McpTasks.Durable](https://www.nuget.org/packages/McpTasks.Durable) | 1.0.0 | McpTasks contributors | Durable, multi-instance MCP Tasks for .NET: a database-backed queue with fenced… |
| 2026-12-22 02:52:46 | [McpTasks.Durable.PostgreSql](https://www.nuget.org/packages/McpTasks.Durable.PostgreSql) | 1.0.0 | McpTasks contributors | PostgreSQL 14+ provider for McpTasks.Durable: dialect and schema scripts, appli… |
| 2026-12-22 02:52:47 | [McpTasks.Durable.SqlServer](https://www.nuget.org/packages/McpTasks.Durable.SqlServer) | 1.0.0 | McpTasks contributors | SQL Server 2019+ and Azure SQL provider for McpTasks.Durable: dialect and schem… |
| 2026-12-22 02:52:48 | [McpTasks.Durable.AzureServiceBus](https://www.nuget.org/packages/McpTasks.Durable.AzureServiceBus) | 1.0.0 | McpTasks contributors | Azure Service Bus signal broker for McpTasks.Durable: replaces the polling betw… |
| 2026-12-22 02:52:49 | [McpTasks.Conformance](https://www.nuget.org/packages/McpTasks.Conformance) | 1.0.0 | McpTasks contributors | xUnit conformance suite for any MCP IMcpTaskStore, including cross-instance tes… |
| 2026-12-22 03:02:25 | [PolyhydraGames.Core.Anagram](https://www.nuget.org/packages/PolyhydraGames.Core.Anagram) | 1.0.1 | Polyhydra Games | String extension methods for checking complete and partial anagrams. |
| 2026-12-22 03:02:56 | [Core.ChatBot](https://www.nuget.org/packages/Core.ChatBot) | 1.6.0 | Polyhydra Games | Reusable chatbot library with AI integration, context aggregation, and memory r… |
| 2026-12-22 03:11:25 | [Manjalabs.Core.Ado.MsSql](https://www.nuget.org/packages/Manjalabs.Core.Ado.MsSql) | 1.0.5-pre-release | Manjalabs | Raw SQL (ADO.NET) access to Microsoft SQL Server for Manjalabs.Core: IDBProvide… |
| 2026-12-22 03:11:36 | [Manjalabs.Core.Ado.MySql](https://www.nuget.org/packages/Manjalabs.Core.Ado.MySql) | 1.0.5-pre-release | Manjalabs | Raw SQL (ADO.NET) access to MySQL for Manjalabs.Core: IDBProvider implementatio… |
| 2026-12-22 03:16:49 | [DngSharp.Dng.Sdk](https://www.nuget.org/packages/DngSharp.Dng.Sdk) | 0.2.0 | dng-net contributors | Managed .NET port of the Adobe DNG SDK: core primitives, TIFF/IFD container par… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
