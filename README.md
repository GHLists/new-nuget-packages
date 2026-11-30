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

## Latest list — 2026-11-30 04:21 UTC

New packages created between 2026-11-30 03:19 UTC and 2026-11-30 04:21 UTC.

[Full CSV](data/new-nuget-packages-2026-11-30T04-21-07-001317Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-11-30 03:37:14 | [Jh.Pipeline](https://www.nuget.org/packages/Jh.Pipeline) | 1.0.0 | 诸葛建国 | 轻量级业务流程管道引擎（零第三方依赖）：把一次业务调用拆分为「校验阶段 → 事务前 → 事务中 → 事务后」四段流水线。 支持 Key/Dependencie… |
| 2026-11-30 03:45:23 | [OpenRobot.Edge.Decision.Client](https://www.nuget.org/packages/OpenRobot.Edge.Decision.Client) | 0.1.0 | OpenRobot | 业务应用接入 EdgeWebApi 决策规则的客户端：规则拉取、应用启动声明。 |
| 2026-11-30 03:48:00 | [XISOSharp.Cli](https://www.nuget.org/packages/XISOSharp.Cli) | 2.2.0 | purelogiccode | XISOSharp command-line tool: create, extract, list, rewrite, compress and archi… |
| 2026-11-30 03:55:06 | [Universal.EcmaScriptModule.AspNetCore](https://www.nuget.org/packages/Universal.EcmaScriptModule.AspNetCore) | 1.0.0 | Andrew Ong | Build and host private local ECMAScript module projects in .NET and ASP.NET Cor… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
