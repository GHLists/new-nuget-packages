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

## Latest list — 2026-12-26 13:19 UTC

New packages created between 2026-12-26 12:21 UTC and 2026-12-26 13:19 UTC.

[Full CSV](data/new-nuget-packages-2026-12-26T13-19-54-65298Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-26 12:32:12 | [Supprocom.CSharp2CUDA.Functions](https://www.nuget.org/packages/Supprocom.CSharp2CUDA.Functions) | 0.1.0 | Supprocom | Commercial or AGPL-3.0. CUDA's device functions, types and threads in C#: write… |
| 2026-12-26 12:32:21 | [Softly.Automation.Templates](https://www.nuget.org/packages/Softly.Automation.Templates) | 0.5.0 | o0lp | Project template for the Softly.Automation QA automation testing framework. One… |
| 2026-12-26 12:34:44 | [OpenDevTools.Avalonia](https://www.nuget.org/packages/OpenDevTools.Avalonia) | 1.0.0 | Sylinko,The Avalonia Project | Modern, open-source local F12 DevTools for Avalonia 12+ with live property edit… |
| 2026-12-26 12:44:18 | [Agash.Webhook.AspNetCore](https://www.nuget.org/packages/Agash.Webhook.AspNetCore) | 1.0.4-dev3 | Agash | Maps the webhook handlers of Agash.Webhook.Abstractions to ASP.NET Core minimal… |
| 2026-12-26 12:54:25 | [ProMax.Dapper](https://www.nuget.org/packages/ProMax.Dapper) | 1.0.0 | 月下德猫 | 零新增依赖的 MySQL Dapper 扩展：会话/UoW/保存点、声明式事务、双向映射、批量、缓存与慢查询监控。 |
| 2026-12-26 12:54:28 | [ProMax.Dapper.Mysql](https://www.nuget.org/packages/ProMax.Dapper.Mysql) | 1.0.0 | 月下德猫 | MySQL 专项 Provider：连接串调优、LOAD DATA 高速导入、参数上限感知分批、暂存表 Upsert 合并。 |
| 2026-12-26 12:54:32 | [ProMax.Dapper.PostgreSql](https://www.nuget.org/packages/ProMax.Dapper.PostgreSql) | 1.0.0 | 月下德猫 | PostgreSQL 专项 Provider：双引号方言、ON CONFLICT 幂等 Upsert、COPY 高速导入、Npgsql 连接调优。 |
| 2026-12-26 12:54:34 | [ProMax.Dapper.Redis](https://www.nuget.org/packages/ProMax.Dapper.Redis) | 1.0.0 | 月下德猫 | Redis 共享查询缓存 Provider：StackExchange.Redis 后端、TTL 抖动、标签失效，可替换主库内存缓存。 |
| 2026-12-26 12:54:38 | [ProMax.Dapper.Sharding](https://www.nuget.org/packages/ProMax.Dapper.Sharding) | 1.0.0 | 月下德猫 | 分库分表 Provider：分片键提取、取模/范围路由、逻辑表到物理表解析、数据源路由。零第三方依赖。 |
| 2026-12-26 12:54:42 | [ProMax.Dapper.Sqlite](https://www.nuget.org/packages/ProMax.Dapper.Sqlite) | 1.0.0 | 月下德猫 | SQLite 专项 Provider：WAL/PRAGMA 调优、ON CONFLICT 幂等 Upsert、单写者友好的分批写入与 busy 重试。 |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
