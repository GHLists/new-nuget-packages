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

## Latest list — 2026-12-15 11:19 UTC

New packages created between 2026-12-15 10:20 UTC and 2026-12-15 11:19 UTC.

[Full CSV](data/new-nuget-packages-2026-12-15T11-19-48-220076Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-15 10:35:45 | [KentOS.Bildirim.Client](https://www.nuget.org/packages/KentOS.Bildirim.Client) | 1.0.0 | KentOS | KentOS.Bildirim bildirim sunucusunun (API v2) .NET istemcisi. SMS, e-posta, FCM… |
| 2026-12-15 10:39:44 | [QClr.Templates](https://www.nuget.org/packages/QClr.Templates) | 0.2.2-preview | Allister Beharry | dotnet new templates for QCLR, C# on QNX 8: qclr-rt (Tier 0, netrt1.0: ahead-of… |
| 2026-12-15 10:49:56 | [Pacem.Mapping](https://www.nuget.org/packages/Pacem.Mapping) | 2.0.1-alberti | Cristian Merighi | Compile-time object mapping: a Roslyn source generator writes new-object, in-pl… |
| 2026-12-15 10:50:46 | [TUnit.Impact.Cli](https://www.nuget.org/packages/TUnit.Impact.Cli) | 1.94.1-beta | Tom Longhurst | Experimental repository-wide TUnit test selection from Git changes before build… |
| 2026-12-15 10:51:36 | [Mma.AI](https://www.nuget.org/packages/Mma.AI) | 11.1.0 | MMA | Provider-agnostic AI/LLM, structured JSON output, embeddings, and OpenTelemetry… |
| 2026-12-15 10:54:46 | [ZL.Iot.Runner.Infrastructure](https://www.nuget.org/packages/ZL.Iot.Runner.Infrastructure) | 1.2.0 | dingyuw | Runner 存储基础设施：SqlSugar 会话、动态表、批量事务、窄表查询与 FieldMapping 写入 |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
