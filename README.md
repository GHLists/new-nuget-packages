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

## Latest list — 2026-12-01 12:20 UTC

New packages created between 2026-12-01 11:22 UTC and 2026-12-01 12:20 UTC.

[Full CSV](data/new-nuget-packages-2026-12-01T12-20-15-467678Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-01 11:26:05 | [PebbleStream.Psosf](https://www.nuget.org/packages/PebbleStream.Psosf) | 0.1.1 | Georgetown Software House, In… | Official library to read, write, validate, sign, verify and diff Pebble Stream… |
| 2026-12-01 11:26:53 | [AcadKit.Primitives](https://www.nuget.org/packages/AcadKit.Primitives) | 1.0.0 | luckychen | AcadKit 共享原语包：缓存键生成（CacheKeyHelper）、XRecord 序列化契约（IDataSerializer / JsonSeriali… |
| 2026-12-01 11:26:55 | [AcadKit.Core](https://www.nuget.org/packages/AcadKit.Core) | 1.0.0 | luckychen | AcadKit 轻量核心：面向 AutoCAD .NET 插件开发的事件驱动框架，解决三大核心难题—— 多文档数据隔离、事件风暴治理、撤销重做数据一致性。 事… |
| 2026-12-01 11:26:56 | [AcadKit.CadTools](https://www.nuget.org/packages/AcadKit.CadTools) | 1.0.0 | luckychen | AcadKit 的 CAD 辅助工具库：实体 / 块 / 图层 / 文字 / 几何 / XRecord / 交互选择等静态工具集， 扩展数据存取内置键前缀隔离… |
| 2026-12-01 11:26:57 | [AcadKit](https://www.nuget.org/packages/AcadKit) | 1.0.0 | luckychen | AcadKit 全量元包 = AcadKit.Primitives（共享原语：缓存键 / 序列化 / 配置） + AcadKit.Core（事件驱动框架：多文… |
| 2026-12-01 11:27:37 | [Meshmakers.Octo.Sdk.PostgreSqlNodes](https://www.nuget.org/packages/Meshmakers.Octo.Sdk.PostgreSqlNodes) | 3.5.90 | meshmakers GmbH and Contribut… | PostgreSQL pipeline nodes |
| 2026-12-01 11:37:10 | [AlibabaCloud.SDK.QwenB2BMed20261201](https://www.nuget.org/packages/AlibabaCloud.SDK.QwenB2BMed20261201) | 1.0.0 | Alibaba Cloud | Alibaba Cloud QwenB2BMed (20261201) SDK Library for .NET |
| 2026-12-01 11:40:46 | [Thinktecture.Runtime.Extensions.EntityFrameworkCore11](https://www.nuget.org/packages/Thinktecture.Runtime.Extensions.EntityFrameworkCore11) | 10.7.0-beta01 | Pawel Gerr | Extends Entity Framework Core to support some components from Thinktecture.Runt… |
| 2026-12-01 11:48:27 | [Quartz.EntityFrameworkCore](https://www.nuget.org/packages/Quartz.EntityFrameworkCore) | 4.9.0 | Marko Lahma, Quartz.NET | Quartz.NET Entity Framework Core integration - the ADO.NET job store's tables i… |
| 2026-12-01 11:51:45 | [Wdc.Rest.Testing](https://www.nuget.org/packages/Wdc.Rest.Testing) | 0.1.0 | WeDoCode Consultoria e Soluçõ… | Test helpers for Cube REST servers: an in-memory ASP.NET host, its REST client… |
| 2026-12-01 11:51:50 | [Wdc.Persistence](https://www.nuget.org/packages/Wdc.Persistence) | 0.1.0 | WeDoCode Consultoria e Soluçõ… | Cube persistence: JSON-projection ORM over ADO.NET, criteria translation and am… |
| 2026-12-01 11:51:54 | [Wdc.Persistence.SqlServer](https://www.nuget.org/packages/Wdc.Persistence.SqlServer) | 0.1.0 | WeDoCode Consultoria e Soluçõ… | SQL Server 2025 dialect for Cube persistence (Microsoft.Data.SqlClient). |
| 2026-12-01 11:51:59 | [Wdc.Rest](https://www.nuget.org/packages/Wdc.Rest) | 0.1.0 | WeDoCode Consultoria e Soluçõ… | Cube REST contract: routes, headers, request and response bodies, error mapping. |
| 2026-12-01 11:52:11 | [Wdc.Generators](https://www.nuget.org/packages/Wdc.Generators) | 0.1.0 | WeDoCode Consultoria e Soluçõ… | Writes the entities, criteria and SQL repositories of a Cube application from J… |
| 2026-12-01 11:52:15 | [Wdc.Cube.Templates](https://www.nuget.org/packages/Wdc.Cube.Templates) | 0.1.0 | WeDoCode Consultoria e Soluçõ… | dotnet new templates for Cube: cube-blazor, a Blazor Server application on Post… |
| 2026-12-01 11:52:18 | [Wdc.Rest.Client](https://www.nuget.org/packages/Wdc.Rest.Client) | 0.1.0 | WeDoCode Consultoria e Soluçõ… | Cube REST client: remote repositories and remote transactions over HttpClient. |
| 2026-12-01 11:52:22 | [Wdc.Cube.Avalonia](https://www.nuget.org/packages/Wdc.Cube.Avalonia) | 0.1.0 | WeDoCode Consultoria e Soluçõ… | Avalonia renderer for Cube scopes (desktop). |
| 2026-12-01 11:52:27 | [Wdc.Cube.Remote.Server](https://www.nuget.org/packages/Wdc.Cube.Remote.Server) | 0.1.0 | WeDoCode Consultoria e Soluçõ… | Cube remote views host: presenters on ASP.NET Core, scopes drawn by the browser… |
| 2026-12-01 11:52:30 | [Wdc.Persistence.PostgreSql](https://www.nuget.org/packages/Wdc.Persistence.PostgreSql) | 0.1.0 | WeDoCode Consultoria e Soluçõ… | PostgreSQL dialect for Cube persistence (Npgsql). |
| 2026-12-01 11:52:35 | [Wdc.Cube.Codec](https://www.nuget.org/packages/Wdc.Cube.Codec) | 0.1.0 | WeDoCode Consultoria e Soluçõ… | AES-SIV address codec for Cube's history (compatible with the TypeScript versio… |
| 2026-12-01 11:52:41 | [Wdc.Cube.Blazor](https://www.nuget.org/packages/Wdc.Cube.Blazor) | 0.1.0 | WeDoCode Consultoria e Soluçõ… | Blazor renderer for Cube scopes (Server and WebAssembly). |
| 2026-12-01 11:52:46 | [Wdc.Cube.Maui](https://www.nuget.org/packages/Wdc.Cube.Maui) | 0.1.0 | WeDoCode Consultoria e Soluçõ… | .NET MAUI renderer for Cube scopes, with MauiReactor (Android, iOS). |
| 2026-12-01 11:52:52 | [Wdc.Cube.Remote.Blazor](https://www.nuget.org/packages/Wdc.Cube.Remote.Blazor) | 0.1.0 | WeDoCode Consultoria e Soluçõ… | Cube remote views client for Blazor WebAssembly: the scopes of a remote host dr… |
| 2026-12-01 11:52:57 | [Wdc.Rest.Server](https://www.nuget.org/packages/Wdc.Rest.Server) | 0.1.0 | WeDoCode Consultoria e Soluçõ… | Cube REST server: repository RPC, per-request transactions and remote transacti… |
| 2026-12-01 11:53:03 | [Wdc.Cube](https://www.nuget.org/packages/Wdc.Cube) | 0.1.0 | WeDoCode Consultoria e Soluçõ… | Cube: presentation layer orchestrating presenters and scopes through a cube of… |
| 2026-12-01 11:53:06 | [Wdc.Cube.Remote](https://www.nuget.org/packages/Wdc.Cube.Remote) | 0.1.0 | WeDoCode Consultoria e Soluçõ… | Cube remote views: scopes and events over the bridge protocol (compatible with… |
| 2026-12-01 11:53:13 | [Wdc.Domain](https://www.nuget.org/packages/Wdc.Domain) | 0.1.0 | WeDoCode Consultoria e Soluçõ… | Cube domain contracts: entity models, criteria, projection by example, codecs,… |
| 2026-12-01 11:53:19 | [Wdc.Cube.Testing](https://www.nuget.org/packages/Wdc.Cube.Testing) | 0.1.0 | WeDoCode Consultoria e Soluçõ… | Test helpers for Cube presentation code, without any renderer. |
| 2026-12-01 12:02:46 | [KubeOps.Aspire.Hosting](https://www.nuget.org/packages/KubeOps.Aspire.Hosting) | 15.0.0 | Christoph Bühler | .NET Aspire hosting integration for KubeOps operators. Adds an AddKubeOps exten… |
| 2026-12-01 12:03:31 | [Admniti.DesignSystem](https://www.nuget.org/packages/Admniti.DesignSystem) | 0.5.0 | Admniti | Design system do SESI: componentes Blazor e tokens de design. |
| 2026-12-01 12:09:05 | [uSync.Umbraco.Commerce.Complete](https://www.nuget.org/packages/uSync.Umbraco.Commerce.Complete) | 17.2.0 | Umbraco Community | uSync.Complete push and pull menus for Umbraco Commerce store settings |
| 2026-12-01 12:13:08 | [Resrcify.SharedKernel.Sagas.Testing](https://www.nuget.org/packages/Resrcify.SharedKernel.Sagas.Testing) | 5.0.0 | Rickard Marjanovic (@rmarjano… | Test harness for Resrcify.SharedKernel.Sagas: runs a state machine saga without… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
