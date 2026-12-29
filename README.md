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

## Latest list — 2026-12-29 23:19 UTC

New packages created between 2026-12-29 22:19 UTC and 2026-12-29 23:19 UTC.

[Full CSV](data/new-nuget-packages-2026-12-29T23-19-07-386162Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-29 22:26:49 | [Qodalis.Server.Abstractions](https://www.nuget.org/packages/Qodalis.Server.Abstractions) | 3.1.0 | Nicolae Lupei | Interfaces and base classes for building commands and plugins of a Qodalis serv… |
| 2026-12-29 22:26:51 | [Qodalis.Server](https://www.nuget.org/packages/Qodalis.Server) | 3.1.0 | Nicolae Lupei | The Qodalis server for ASP.NET Core: a back office you extend with plugins, ope… |
| 2026-12-29 22:26:53 | [Qodalis.Server.Plugin.DataExplorer.Postgres](https://www.nuget.org/packages/Qodalis.Server.Plugin.DataExplorer.Postgres) | 3.1.0 | Nicolae Lupei | PostgreSQL data explorer provider plugin for Qodalis Server |
| 2026-12-29 22:26:55 | [Qodalis.Server.Plugin.Config.EfCore](https://www.nuget.org/packages/Qodalis.Server.Plugin.Config.EfCore) | 3.1.0 | Nicolae Lupei | Entity Framework Core store for the config providers of Qodalis Server: writabl… |
| 2026-12-29 22:26:57 | [Qodalis.Server.Plugin.Flows](https://www.nuget.org/packages/Qodalis.Server.Plugin.Flows) | 3.1.0 | Nicolae Lupei | Flows plugin for Qodalis Server: automations built from triggers, steps and bra… |
| 2026-12-29 22:26:59 | [Qodalis.Server.Plugin.Databases.EfCore](https://www.nuget.org/packages/Qodalis.Server.Plugin.Databases.EfCore) | 3.1.0 | Nicolae Lupei | EF Core for the Qodalis CLI databases plugin: a DbContext's migrations shown, a… |
| 2026-12-29 22:27:01 | [Qodalis.Server.Plugin.DataExplorer.Mongo](https://www.nuget.org/packages/Qodalis.Server.Plugin.DataExplorer.Mongo) | 3.1.0 | Nicolae Lupei | MongoDB data explorer provider plugin for Qodalis Server |
| 2026-12-29 22:27:03 | [Qodalis.Server.Plugin.FileSystem.Sqlite](https://www.nuget.org/packages/Qodalis.Server.Plugin.FileSystem.Sqlite) | 3.1.0 | Nicolae Lupei | SQLite persistence provider for Qodalis Server file storage |
| 2026-12-29 22:27:05 | [Qodalis.Server.Plugin.Identity](https://www.nuget.org/packages/Qodalis.Server.Plugin.Identity) | 3.1.0 | Nicolae Lupei | Identity plugin for Qodalis Server: sign in with external providers (the provid… |
| 2026-12-29 22:27:06 | [Qodalis.Server.Plugin.DataExplorer.Mssql](https://www.nuget.org/packages/Qodalis.Server.Plugin.DataExplorer.Mssql) | 3.1.0 | Nicolae Lupei | MS SQL Server data explorer provider plugin for Qodalis Server |
| 2026-12-29 22:27:08 | [Qodalis.Server.Plugin.Cache.Redis](https://www.nuget.org/packages/Qodalis.Server.Plugin.Cache.Redis) | 3.1.0 | Nicolae Lupei | The cache of the Qodalis Server in Redis, shared by every copy of the server: e… |
| 2026-12-29 22:27:10 | [Qodalis.Server.Plugin.Secrets.Azure](https://www.nuget.org/packages/Qodalis.Server.Plugin.Secrets.Azure) | 3.1.0 | Nicolae Lupei | Azure Key Vault as an external backend of the Qodalis Server's secrets vault: m… |
| 2026-12-29 22:27:12 | [Qodalis.Server.Plugin.Reports.Pdf](https://www.nuget.org/packages/Qodalis.Server.Plugin.Reports.Pdf) | 3.1.0 | Nicolae Lupei | PDF and PNG export for the reports plugin of Qodalis Server: the HTML report pr… |
| 2026-12-29 22:27:14 | [Qodalis.Server.Plugin.Identity.GitHub](https://www.nuget.org/packages/Qodalis.Server.Plugin.Identity.GitHub) | 3.1.0 | Nicolae Lupei | GitHub sign-in for the identity plugin of Qodalis Server: OAuth authorization c… |
| 2026-12-29 22:27:16 | [Qodalis.Server.Plugin.Admin](https://www.nuget.org/packages/Qodalis.Server.Plugin.Admin) | 3.1.0 | Nicolae Lupei | Admin plugin for Qodalis Server: the Qodalis Console (the web interface of a Qo… |
| 2026-12-29 22:27:18 | [Qodalis.Server.Plugin.Audit.EfCore](https://www.nuget.org/packages/Qodalis.Server.Plugin.Audit.EfCore) | 3.1.0 | Nicolae Lupei | Entity Framework Core store for the Qodalis Server audit log (audit plugin) |
| 2026-12-29 22:27:20 | [Qodalis.Server.Plugin.Flows.EfCore](https://www.nuget.org/packages/Qodalis.Server.Plugin.Flows.EfCore) | 3.1.0 | Nicolae Lupei | Entity Framework Core store for the Qodalis Server flows plugin: its own DbCont… |
| 2026-12-29 22:27:21 | [Qodalis.Server.Plugin.FileSystem.Json](https://www.nuget.org/packages/Qodalis.Server.Plugin.FileSystem.Json) | 3.1.0 | Nicolae Lupei | JSON file persistence provider for Qodalis Server file storage |
| 2026-12-29 22:27:23 | [Qodalis.Server.Plugin.Content.EfCore](https://www.nuget.org/packages/Qodalis.Server.Plugin.Content.EfCore) | 3.1.0 | Nicolae Lupei | Entity Framework Core store for the Qodalis Server content plugin: its own DbCo… |
| 2026-12-29 22:27:25 | [Qodalis.Server.Plugin.Docker](https://www.nuget.org/packages/Qodalis.Server.Plugin.Docker) | 3.1.0 | Nicolae Lupei | Docker for Qodalis Server: containers, images, compose stacks, volumes and netw… |
| 2026-12-29 22:27:27 | [Qodalis.Server.Plugin.Tasks.EfCore](https://www.nuget.org/packages/Qodalis.Server.Plugin.Tasks.EfCore) | 3.1.0 | Nicolae Lupei | Entity Framework Core store for the Qodalis Server tasks plugin: its own DbCont… |
| 2026-12-29 22:27:29 | [Qodalis.Server.Plugin.DataExplorer.Redis](https://www.nuget.org/packages/Qodalis.Server.Plugin.DataExplorer.Redis) | 3.1.0 | Nicolae Lupei | Redis data explorer provider plugin for Qodalis Server |
| 2026-12-29 22:27:31 | [Qodalis.Server.Plugin.Database.Postgres](https://www.nuget.org/packages/Qodalis.Server.Plugin.Database.Postgres) | 3.1.0 | Nicolae Lupei | The PostgreSQL driver of Qodalis Server: Npgsql (ADO.NET, for the databases plu… |
| 2026-12-29 22:27:33 | [Qodalis.Server.Plugin.Audit](https://www.nuget.org/packages/Qodalis.Server.Plugin.Audit) | 3.1.0 | Nicolae Lupei | Audit log plugin for Qodalis Server: who did what and when, with an API for the… |
| 2026-12-29 22:27:34 | [Qodalis.Server.Plugin.Tasks](https://www.nuget.org/packages/Qodalis.Server.Plugin.Tasks) | 3.1.0 | Nicolae Lupei | Tasks plugin for Qodalis Server: projects with a board and a list, tasks with a… |
| 2026-12-29 22:27:36 | [Qodalis.Server.Plugin.Events.EfCore](https://www.nuget.org/packages/Qodalis.Server.Plugin.Events.EfCore) | 3.1.0 | Nicolae Lupei | Database events transport for the Qodalis Server over Entity Framework Core: ev… |
| 2026-12-29 22:27:38 | [Qodalis.Server.Plugin.Messaging.Fcm](https://www.nuget.org/packages/Qodalis.Server.Plugin.Messaging.Fcm) | 3.1.0 | Nicolae Lupei | Firebase Cloud Messaging (push) provider for the Qodalis Server messaging plugin |
| 2026-12-29 22:27:40 | [Qodalis.Server.Plugin.Config.Redis](https://www.nuget.org/packages/Qodalis.Server.Plugin.Config.Redis) | 3.1.0 | Nicolae Lupei | Redis store for the config providers of Qodalis Server: writable settings in on… |
| 2026-12-29 22:27:42 | [Qodalis.Server.Plugin.Secrets.HashiCorp](https://www.nuget.org/packages/Qodalis.Server.Plugin.Secrets.HashiCorp) | 3.1.0 | Nicolae Lupei | HashiCorp Vault (KV v2 and v1) as an external backend of the Qodalis Server's s… |
| 2026-12-29 22:27:43 | [Qodalis.Server.Plugin.Logs.Seq](https://www.nuget.org/packages/Qodalis.Server.Plugin.Logs.Seq) | 3.1.0 | Nicolae Lupei | Seq logs plugin for Qodalis Server: sends the server's logs to Seq, tagged with… |
| 2026-12-29 22:27:45 | [Qodalis.Server.Plugin.Weather](https://www.nuget.org/packages/Qodalis.Server.Plugin.Weather) | 3.1.0 | Nicolae Lupei | Weather command plugin for Qodalis Server |
| 2026-12-29 22:27:47 | [Qodalis.Server.Plugin.FileSystem.EfCore](https://www.nuget.org/packages/Qodalis.Server.Plugin.FileSystem.EfCore) | 3.1.0 | Nicolae Lupei | Entity Framework Core persistence provider for Qodalis Server file storage |
| 2026-12-29 22:27:49 | [Qodalis.Server.Plugin.Messaging](https://www.nuget.org/packages/Qodalis.Server.Plugin.Messaging) | 3.1.0 | Nicolae Lupei | Messaging plugin for Qodalis Server: email, SMS, push and chat through provider… |
| 2026-12-29 22:27:51 | [Qodalis.Server.Plugin.Reports](https://www.nuget.org/packages/Qodalis.Server.Plugin.Reports) | 3.1.0 | Nicolae Lupei | Reports plugin for Qodalis Server: report definitions (parameters, datasets, st… |
| 2026-12-29 22:27:53 | [Qodalis.Server.Plugin.Content](https://www.nuget.org/packages/Qodalis.Server.Plugin.Content) | 3.1.0 | Nicolae Lupei | Content plugin for Qodalis Server: articles and news links with categories, tag… |
| 2026-12-29 22:27:55 | [Qodalis.Server.Plugin.Jobs.EfCore](https://www.nuget.org/packages/Qodalis.Server.Plugin.Jobs.EfCore) | 3.1.0 | Nicolae Lupei | Entity Framework Core persistence provider for Qodalis Server job storage |
| 2026-12-29 22:27:57 | [Qodalis.Server.Plugin.Messaging.Resend](https://www.nuget.org/packages/Qodalis.Server.Plugin.Messaging.Resend) | 3.1.0 | Nicolae Lupei | Resend email provider for the Qodalis Server messaging plugin, with delivery we… |
| 2026-12-29 22:27:59 | [Qodalis.Server.Plugin.Users](https://www.nuget.org/packages/Qodalis.Server.Plugin.Users) | 3.1.0 | Nicolae Lupei | User management plugin for Qodalis Server — authentication, sessions, groups, a… |
| 2026-12-29 22:28:01 | [Qodalis.Server.Plugin.FileSystem](https://www.nuget.org/packages/Qodalis.Server.Plugin.FileSystem) | 3.1.0 | Nicolae Lupei | Pluggable file storage abstraction for Qodalis Server with InMemory and OS file… |
| 2026-12-29 22:28:02 | [Qodalis.Server.Plugin.Databases](https://www.nuget.org/packages/Qodalis.Server.Plugin.Databases) | 3.1.0 | Nicolae Lupei | Databases for Qodalis Server: size, connections, load and largest tables of Pos… |
| 2026-12-29 22:28:04 | [Qodalis.Server.Plugin.Events.RabbitMq](https://www.nuget.org/packages/Qodalis.Server.Plugin.Events.RabbitMq) | 3.1.0 | Nicolae Lupei | RabbitMQ events transport for the Qodalis Server: every copy sees every event,… |
| 2026-12-29 22:28:06 | [Qodalis.Server.Plugin.Messaging.Smtp](https://www.nuget.org/packages/Qodalis.Server.Plugin.Messaging.Smtp) | 3.1.0 | Nicolae Lupei | SMTP email provider for the Qodalis Server messaging plugin (MailKit) |
| 2026-12-29 22:28:08 | [Qodalis.Server.Plugin.Reports.EfCore](https://www.nuget.org/packages/Qodalis.Server.Plugin.Reports.EfCore) | 3.1.0 | Nicolae Lupei | Entity Framework Core store for the Qodalis Server reports plugin: its own DbCo… |
| 2026-12-29 22:28:10 | [Qodalis.Server.Plugin.DataExplorer.EfCore](https://www.nuget.org/packages/Qodalis.Server.Plugin.DataExplorer.EfCore) | 3.1.0 | Nicolae Lupei | Entity Framework Core store for the saved queries of the Qodalis Server data ex… |
| 2026-12-29 22:28:11 | [Qodalis.Server.Plugin.PublicApi](https://www.nuget.org/packages/Qodalis.Server.Plugin.PublicApi) | 3.1.0 | Nicolae Lupei | Public API plugin for Qodalis Server: host routes guarded by host tokens with p… |
| 2026-12-29 22:28:13 | [Qodalis.Server.Plugin.Jobs](https://www.nuget.org/packages/Qodalis.Server.Plugin.Jobs) | 3.1.0 | Nicolae Lupei | Job scheduling plugin for Qodalis Server |
| 2026-12-29 22:28:15 | [Qodalis.Server.Plugin.DataExplorer.Mysql](https://www.nuget.org/packages/Qodalis.Server.Plugin.DataExplorer.Mysql) | 3.1.0 | Nicolae Lupei | MySQL data explorer provider plugin for Qodalis Server |
| 2026-12-29 22:28:17 | [Qodalis.Server.Plugin.Messaging.Telegram](https://www.nuget.org/packages/Qodalis.Server.Plugin.Messaging.Telegram) | 3.1.0 | Nicolae Lupei | Telegram bot (chat) provider for the Qodalis Server messaging plugin |
| 2026-12-29 22:28:19 | [Qodalis.Server.Plugin.Messaging.EfCore](https://www.nuget.org/packages/Qodalis.Server.Plugin.Messaging.EfCore) | 3.1.0 | Nicolae Lupei | Entity Framework Core store for the Qodalis Server messaging plugin: its own Db… |
| 2026-12-29 22:28:21 | [Qodalis.Server.Plugin.Docs](https://www.nuget.org/packages/Qodalis.Server.Plugin.Docs) | 3.1.0 | Nicolae Lupei | Docs plugin for Qodalis Server: markdown guides from folders or code, with fron… |
| 2026-12-29 22:28:23 | [Qodalis.Server.Plugin.FileSystem.S3](https://www.nuget.org/packages/Qodalis.Server.Plugin.FileSystem.S3) | 3.1.0 | Nicolae Lupei | Amazon S3 storage provider for Qodalis Server file storage |
| 2026-12-29 22:28:25 | [Qodalis.Server.Plugin.PublicApi.EfCore](https://www.nuget.org/packages/Qodalis.Server.Plugin.PublicApi.EfCore) | 3.1.0 | Nicolae Lupei | Entity Framework Core store for the Qodalis Server public API's usage counters… |
| 2026-12-29 22:28:27 | [Qodalis.Server.Plugin.Secrets.Aws](https://www.nuget.org/packages/Qodalis.Server.Plugin.Secrets.Aws) | 3.1.0 | Nicolae Lupei | AWS Secrets Manager (signed by hand with AWS Signature Version 4, HttpClient on… |
| 2026-12-29 22:28:29 | [Qodalis.Server.Plugin.Database.SqlServer](https://www.nuget.org/packages/Qodalis.Server.Plugin.Database.SqlServer) | 3.1.0 | Nicolae Lupei | The SQL Server driver of Qodalis Server: Microsoft.Data.SqlClient (ADO.NET, for… |
| 2026-12-29 22:28:30 | [Qodalis.Server.Plugin.Portal](https://www.nuget.org/packages/Qodalis.Server.Plugin.Portal) | 3.1.0 | Nicolae Lupei | Portal plugin for Qodalis Server: the prebuilt documentation site (guides and A… |
| 2026-12-29 22:28:32 | [Qodalis.Server.Plugin.Reports.Xlsx](https://www.nuget.org/packages/Qodalis.Server.Plugin.Reports.Xlsx) | 3.1.0 | Nicolae Lupei | Excel (xlsx) export for the reports plugin of Qodalis Server: a Summary sheet a… |
| 2026-12-29 22:28:34 | [Qodalis.Server.Plugin.Users.EfCore](https://www.nuget.org/packages/Qodalis.Server.Plugin.Users.EfCore) | 3.1.0 | Nicolae Lupei | Entity Framework Core stores for the Qodalis Server users plugin (API tokens) a… |
| 2026-12-29 22:28:36 | [Qodalis.Server.Plugin.DataExplorer.Elasticsearch](https://www.nuget.org/packages/Qodalis.Server.Plugin.DataExplorer.Elasticsearch) | 3.1.0 | Nicolae Lupei | Elasticsearch data explorer provider plugin for Qodalis Server |
| 2026-12-29 22:28:38 | [Qodalis.Server.Plugin.DataExplorer.Sql](https://www.nuget.org/packages/Qodalis.Server.Plugin.DataExplorer.Sql) | 3.1.0 | Nicolae Lupei | SQLite data explorer provider plugin for Qodalis Server |
| 2026-12-29 22:28:40 | [Qodalis.Server.Plugin.Aws](https://www.nuget.org/packages/Qodalis.Server.Plugin.Aws) | 3.1.0 | Nicolae Lupei | AWS cloud resource management plugin for Qodalis Server |
| 2026-12-29 22:33:56 | [ValenceWorks.Packboat.Client](https://www.nuget.org/packages/ValenceWorks.Packboat.Client) | 0.2.0 | Valence Works | Defines, builds and deploys applications with Packboat, from C#. |
| 2026-12-29 22:34:13 | [DevEnvy.CodeGuidelines](https://www.nuget.org/packages/DevEnvy.CodeGuidelines) | 1.0.0 | DevEnvy | Analyzers, rule severities, build defaults and test settings for DevEnvy .NET r… |
| 2026-12-29 22:43:53 | [Akka.Reminders.MySql](https://www.nuget.org/packages/Akka.Reminders.MySql) | 1.5.77 | Akka.NET Team | MySQL storage implementation for Akka.Reminders. |
| 2026-12-29 22:43:55 | [Akka.Reminders.Sql.Shared](https://www.nuget.org/packages/Akka.Reminders.Sql.Shared) | 1.5.77 | Akka.NET Team | Shared SQL storage infrastructure for Akka.Reminders providers. |
| 2026-12-29 22:47:15 | [WindowsFormsClasses](https://www.nuget.org/packages/WindowsFormsClasses) | 1.0.0 | drsounds | A Windows Forms document/view library inspired by MFC. |
| 2026-12-29 22:55:28 | [Surly.Curl](https://www.nuget.org/packages/Surly.Curl) | 1.0.0 | Stewart Scott Rogers | A complete managed C# reimplementation of curl and libcurl for .NET 10: no nati… |
| 2026-12-29 22:55:30 | [Surly.Curl.Api](https://www.nuget.org/packages/Surly.Curl.Api) | 1.0.0 | Stewart Scott Rogers | A complete managed C# reimplementation of curl and libcurl for .NET 10: no nati… |
| 2026-12-29 22:55:32 | [Surly.Curl.Mcp](https://www.nuget.org/packages/Surly.Curl.Mcp) | 1.0.0 | Stewart Scott Rogers | A complete managed C# reimplementation of curl and libcurl for .NET 10: no nati… |
| 2026-12-29 22:55:34 | [Surly.Curl.Mcp.linux-arm64](https://www.nuget.org/packages/Surly.Curl.Mcp.linux-arm64) | 1.0.0 | Stewart Scott Rogers | A complete managed C# reimplementation of curl and libcurl for .NET 10: no nati… |
| 2026-12-29 22:55:37 | [Surly.Curl.Mcp.linux-x64](https://www.nuget.org/packages/Surly.Curl.Mcp.linux-x64) | 1.0.0 | Stewart Scott Rogers | A complete managed C# reimplementation of curl and libcurl for .NET 10: no nati… |
| 2026-12-29 22:55:40 | [Surly.Curl.Mcp.osx-arm64](https://www.nuget.org/packages/Surly.Curl.Mcp.osx-arm64) | 1.0.0 | Stewart Scott Rogers | A complete managed C# reimplementation of curl and libcurl for .NET 10: no nati… |
| 2026-12-29 22:55:42 | [Surly.Curl.Mcp.osx-x64](https://www.nuget.org/packages/Surly.Curl.Mcp.osx-x64) | 1.0.0 | Stewart Scott Rogers | A complete managed C# reimplementation of curl and libcurl for .NET 10: no nati… |
| 2026-12-29 22:55:45 | [Surly.Curl.Mcp.win-arm64](https://www.nuget.org/packages/Surly.Curl.Mcp.win-arm64) | 1.0.0 | Stewart Scott Rogers | A complete managed C# reimplementation of curl and libcurl for .NET 10: no nati… |
| 2026-12-29 22:55:48 | [Surly.Curl.Mcp.win-x64](https://www.nuget.org/packages/Surly.Curl.Mcp.win-x64) | 1.0.0 | Stewart Scott Rogers | A complete managed C# reimplementation of curl and libcurl for .NET 10: no nati… |
| 2026-12-29 22:55:50 | [Surly.Curl.linux-arm64](https://www.nuget.org/packages/Surly.Curl.linux-arm64) | 1.0.0 | Stewart Scott Rogers | A complete managed C# reimplementation of curl and libcurl for .NET 10: no nati… |
| 2026-12-29 22:55:52 | [Surly.Curl.linux-x64](https://www.nuget.org/packages/Surly.Curl.linux-x64) | 1.0.0 | Stewart Scott Rogers | A complete managed C# reimplementation of curl and libcurl for .NET 10: no nati… |
| 2026-12-29 22:55:55 | [Surly.Curl.osx-arm64](https://www.nuget.org/packages/Surly.Curl.osx-arm64) | 1.0.0 | Stewart Scott Rogers | A complete managed C# reimplementation of curl and libcurl for .NET 10: no nati… |
| 2026-12-29 22:55:57 | [Surly.Curl.osx-x64](https://www.nuget.org/packages/Surly.Curl.osx-x64) | 1.0.0 | Stewart Scott Rogers | A complete managed C# reimplementation of curl and libcurl for .NET 10: no nati… |
| 2026-12-29 22:55:59 | [Surly.Curl.win-arm64](https://www.nuget.org/packages/Surly.Curl.win-arm64) | 1.0.0 | Stewart Scott Rogers | A complete managed C# reimplementation of curl and libcurl for .NET 10: no nati… |
| 2026-12-29 22:56:02 | [Surly.Curl.win-x64](https://www.nuget.org/packages/Surly.Curl.win-x64) | 1.0.0 | Stewart Scott Rogers | A complete managed C# reimplementation of curl and libcurl for .NET 10: no nati… |
| 2026-12-29 22:56:03 | [Surly.Libcurl](https://www.nuget.org/packages/Surly.Libcurl) | 1.0.0 | Stewart Scott Rogers | A complete managed C# reimplementation of curl and libcurl for .NET 10: no nati… |
| 2026-12-29 23:07:08 | [StellarAdmin.Mcp.EntityFrameworkCore](https://www.nuget.org/packages/StellarAdmin.Mcp.EntityFrameworkCore) | 0.116.0 | Jerrie Pelser | StellarAdmin Model Context Protocol (MCP) integration for Entity Framework Core… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
