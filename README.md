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

## Latest list — 2026-12-09 23:18 UTC

New packages created between 2026-12-09 22:20 UTC and 2026-12-09 23:18 UTC.

[Full CSV](data/new-nuget-packages-2026-12-09T23-18-58-063454Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-09 22:28:22 | [ScuroGuardiano.LibC](https://www.nuget.org/packages/ScuroGuardiano.LibC) | 0.1.0 | ScuroGuardiano,Tom Deseyn | Raw bindings to Linux and glibc APIs (syscalls, constants and structs up to Lin… |
| 2026-12-09 22:29:12 | [WorkOS.WorkloadIdentity.Aws](https://www.nuget.org/packages/WorkOS.WorkloadIdentity.Aws) | 0.1.0 | WorkOS | AWS STS identity token provider for workload identity federation with WorkOS.ne… |
| 2026-12-09 22:36:12 | [WorkOS.WorkloadIdentity.Gcp](https://www.nuget.org/packages/WorkOS.WorkloadIdentity.Gcp) | 0.1.0 | WorkOS | Google Cloud metadata server identity token provider for workload identity fede… |
| 2026-12-09 22:37:12 | [WorkOS.WorkloadIdentity.GitHubActions](https://www.nuget.org/packages/WorkOS.WorkloadIdentity.GitHubActions) | 0.1.0 | WorkOS | GitHub Actions identity token provider for workload identity federation with Wo… |
| 2026-12-09 22:37:47 | [Cortad](https://www.nuget.org/packages/Cortad) | 1.0.0 | Cortad | Sends each turn of an app's AI to Cortad Deming. |
| 2026-12-09 22:38:35 | [Xanadu.Audio.Miniaudio.Bindings](https://www.nuget.org/packages/Xanadu.Audio.Miniaudio.Bindings) | 0.11.25.1 | Marius Keuck | C# bindings for miniaudio 0.11.25 on Windows, Linux, macOS, Android and iOS, wi… |
| 2026-12-09 22:45:06 | [Majorsilence.Sql2Postgre.Translation](https://www.nuget.org/packages/Majorsilence.Sql2Postgre.Translation) | 0.1.0 | Peter Gill | Translates SQL Server schema and T-SQL code to PostgreSQL. Part of Majorsilence… |
| 2026-12-09 22:45:07 | [Majorsilence.Sql2Postgre.Compat](https://www.nuget.org/packages/Majorsilence.Sql2Postgre.Compat) | 0.1.0 | Peter Gill | Optional mssql_compat helper functions, in plain SQL and PL/pgSQL, for T-SQL bu… |
| 2026-12-09 22:45:10 | [Majorsilence.Sql2Postgre.Cli](https://www.nuget.org/packages/Majorsilence.Sql2Postgre.Cli) | 0.1.0 | Peter Gill | sql2pg: assess, convert and migrate a SQL Server database (schema, data and T-S… |
| 2026-12-09 22:45:10 | [Majorsilence.Sql2Postgre.Data](https://www.nuget.org/packages/Majorsilence.Sql2Postgre.Data) | 0.1.0 | Peter Gill | Copies and verifies table data from SQL Server to PostgreSQL with binary COPY.… |
| 2026-12-09 22:45:11 | [Majorsilence.Sql2Postgre.CodeConversion](https://www.nuget.org/packages/Majorsilence.Sql2Postgre.CodeConversion) | 0.1.0 | Peter Gill | Converts C# and VB.NET application code from SQL Server (ADO.NET, Dapper, Dappe… |
| 2026-12-09 22:45:12 | [Majorsilence.Sql2Postgre.Postgres](https://www.nuget.org/packages/Majorsilence.Sql2Postgre.Postgres) | 0.1.0 | Peter Gill | Writes, orders and applies PostgreSQL scripts produced by the translator. Part… |
| 2026-12-09 22:45:13 | [Majorsilence.Sql2Postgre.SqlServer](https://www.nuget.org/packages/Majorsilence.Sql2Postgre.SqlServer) | 0.1.0 | Peter Gill | Reads a SQL Server database's schema and code from its catalog or from T-SQL sc… |
| 2026-12-09 22:45:14 | [Majorsilence.Sql2Postgre.Model](https://www.nuget.org/packages/Majorsilence.Sql2Postgre.Model) | 0.1.0 | Peter Gill | Neutral model of a SQL Server database, conversion diagnostics and options. Par… |
| 2026-12-09 22:54:30 | [ioxide.redis.stackexchange](https://www.nuget.org/packages/ioxide.redis.stackexchange) | 0.37.764 | MDA2AV | Experimental: StackExchange.Redis over the ioxide io_uring runtime. A Tunnel wh… |
| 2026-12-09 23:10:06 | [Platform.Maui.Impeller.Android](https://www.nuget.org/packages/Platform.Maui.Impeller.Android) | 0.1.0-beta | aritchie,redth | The Android host for Platform.Maui.Impeller: each MAUI window is one Activity w… |
| 2026-12-09 23:10:11 | [Platform.Maui.Impeller.Native.Android](https://www.nuget.org/packages/Platform.Maui.Impeller.Native.Android) | 0.1.0-beta | aritchie,redth | Flutter's Impeller (libimpeller.so for arm64-v8a, x86_64 and armeabi-v7a, OpenG… |
| 2026-12-09 23:10:11 | [Platform.Maui.Impeller.MacOS.Essentials](https://www.nuget.org/packages/Platform.Maui.Impeller.MacOS.Essentials) | 0.1.0-beta | aritchie,redth | MAUI Essentials for Platform.Maui.Impeller.MacOS, the Impeller-drawn AppKit hos… |
| 2026-12-09 23:10:12 | [Platform.Maui.Impeller.MacOS](https://www.nuget.org/packages/Platform.Maui.Impeller.MacOS) | 0.1.0-beta | aritchie,redth | The macOS (AppKit) host for Platform.Maui.Impeller: each MAUI window is one NSW… |
| 2026-12-09 23:10:13 | [Platform.Maui.Impeller.Web](https://www.nuget.org/packages/Platform.Maui.Impeller.Web) | 0.1.0-beta | aritchie,redth | The browser host for Platform.Maui.Impeller: a MAUI app on WebAssembly drawn by… |
| 2026-12-09 23:10:14 | [Platform.Maui.Impeller.Native.iOS](https://www.nuget.org/packages/Platform.Maui.Impeller.Native.iOS) | 0.1.0-beta | aritchie,redth | Flutter's Impeller (impeller.framework for devices and simulators) for Platform… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
