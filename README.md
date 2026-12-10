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

## Latest list — 2026-12-10 06:20 UTC

New packages created between 2026-12-10 05:20 UTC and 2026-12-10 06:20 UTC.

[Full CSV](data/new-nuget-packages-2026-12-10T06-20-04-225391Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-10 05:21:10 | [KetPsi.EntityFrameworkCore](https://www.nuget.org/packages/KetPsi.EntityFrameworkCore) | 1.0.0 | KetPsi | Plain EF Core LINQ that runs under Native AOT. A source generator translates ea… |
| 2026-12-10 05:30:19 | [KetPsi.EntityFrameworkCore.SqlServer](https://www.nuget.org/packages/KetPsi.EntityFrameworkCore.SqlServer) | 1.0.0 | KetPsi | SQL Server for KetPsi.EntityFrameworkCore: EF Core LINQ queries translated at b… |
| 2026-12-10 05:33:44 | [Plugin.Maui.Spine.Server.AzureFunctions](https://www.nuget.org/packages/Plugin.Maui.Spine.Server.AzureFunctions) | 0.261210.1909 | Jonatan Söderberg | The endpoints of Spine's server packages (push, sign-in, purchases, AI) as Azur… |
| 2026-12-10 05:33:48 | [Plugin.Maui.Spine.Settings](https://www.nuget.org/packages/Plugin.Maui.Spine.Settings) | 0.261210.1909 | Jonatan Söderberg | The parts every settings page of a Spine app has: an About sheet that shows the… |
| 2026-12-10 05:39:49 | [SmartCore.HtmlBuilder](https://www.nuget.org/packages/SmartCore.HtmlBuilder) | 1.0.0 | SmartCore Contributors | Lightweight .NET HTML builder and renderer with fluent element composition, att… |
| 2026-12-10 05:41:12 | [Bones.Cli](https://www.nuget.org/packages/Bones.Cli) | 0.1.0 | Ariel Espinoza | CLI for creating the skeleton of .NET repositories (single- or multi-package) |
| 2026-12-10 05:45:12 | [ZhEaIsNsAaBn.LayerResponse](https://www.nuget.org/packages/ZhEaIsNsAaBn.LayerResponse) | 0.9.0 | Hassan Ragai | Result pattern for .NET: return success or coded, localizable errors for expect… |
| 2026-12-10 05:51:30 | [Vane.OSGi](https://www.nuget.org/packages/Vane.OSGi) | 1.0.0 | netcasewqs | 面向 .NET 的 OSGi 模块化插件框架实现（程序集 OSGi.NET.dll，命名空间 OSGi）：Bundle 生命周期状态机、服务注册表与服务工厂、… |
| 2026-12-10 05:52:38 | [Tixel.Core](https://www.nuget.org/packages/Tixel.Core) | 0.0.1 | shun suzuki | Tixel .NET binding (). |
| 2026-12-10 05:52:39 | [Tixel.Pattern](https://www.nuget.org/packages/Tixel.Pattern) | 0.0.1 | shun suzuki | Tixel .NET binding (). |
| 2026-12-10 05:52:39 | [Tixel](https://www.nuget.org/packages/Tixel) | 0.0.1 | shun suzuki | Tixel .NET binding (). |
| 2026-12-10 05:52:40 | [Tixel.Modulation](https://www.nuget.org/packages/Tixel.Modulation) | 0.0.1 | shun suzuki | Tixel .NET binding (). |
| 2026-12-10 05:52:40 | [Tixel.Pattern.Holo](https://www.nuget.org/packages/Tixel.Pattern.Holo) | 0.0.1 | shun suzuki | Tixel .NET binding (). |
| 2026-12-10 05:55:41 | [Robbiblubber.Data.MongoDb](https://www.nuget.org/packages/Robbiblubber.Data.MongoDb) | 2.0.2 | Alexander Lang | The library provides an ADO.NET provider for MongoDB. |
| 2026-12-10 05:57:07 | [MinimalApi.Extensions.Cache.Npgsql](https://www.nuget.org/packages/MinimalApi.Extensions.Cache.Npgsql) | 1.0.4 | CocaineCoder | Redis-like distributed cache for MinimalApi on PostgreSQL, implementing IDistri… |
| 2026-12-10 05:59:44 | [Robbiblubber.Data.MongoDb.JavaScript](https://www.nuget.org/packages/Robbiblubber.Data.MongoDb.JavaScript) | 2.0.2 | Alexander Lang | The library provides JavaScript support for the robbiblubber.org MongoDB ADO.NE… |
| 2026-12-10 06:00:10 | [Robbiblubber.Data.MongoDb.Sql](https://www.nuget.org/packages/Robbiblubber.Data.MongoDb.Sql) | 2.0.2 | Alexander Lang | The library provides SQL support for the robbiblubber.org MongoDB ADO.NET provi… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
