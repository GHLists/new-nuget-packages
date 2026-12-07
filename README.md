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

## Latest list — 2026-12-07 02:22 UTC

New packages created between 2026-12-07 01:20 UTC and 2026-12-07 02:22 UTC.

[Full CSV](data/new-nuget-packages-2026-12-07T02-22-37-954691Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-07 01:30:49 | [leightonb.CallFlow](https://www.nuget.org/packages/leightonb.CallFlow) | 1.0.0 | leightonblyth | A local web app that draws the call graph from any function across your C# solu… |
| 2026-12-07 01:36:52 | [SbModbus.PipeStream](https://www.nuget.org/packages/SbModbus.PipeStream) | 0.7.0 | MonoLogueChi | Named pipe and anonymous pipe transports for SbModbus. |
| 2026-12-07 01:43:53 | [OpenAutoMapper.Sql.SqlServer](https://www.nuget.org/packages/OpenAutoMapper.Sql.SqlServer) | 1.1.1 | D. Ivahno | SQL Server provider for OpenAutoMapper.Sql: build-time SQL mapping for Microsof… |
| 2026-12-07 01:43:54 | [OpenAutoMapper.Sql](https://www.nuget.org/packages/OpenAutoMapper.Sql) | 1.1.1 | D. Ivahno | Build-time SQL mapping without an ORM, provider-neutral core: [Sql] partial met… |
| 2026-12-07 01:43:54 | [OpenAutoMapper.Sql.Testing](https://www.nuget.org/packages/OpenAutoMapper.Sql.Testing) | 1.1.1 | D. Ivahno | Schema checks for OpenAutoMapper.Sql: verifies every generated query against a… |
| 2026-12-07 01:43:58 | [OpenAutoMapper.Cli](https://www.nuget.org/packages/OpenAutoMapper.Cli) | 1.1.1 | D. Ivahno | The oam tool for OpenAutoMapper.Sql: scaffold C# table metadata and row types f… |
| 2026-12-07 01:45:26 | [Cails.Sdk](https://www.nuget.org/packages/Cails.Sdk) | 0.2.0 | Cails Contributors | Package Description |
| 2026-12-07 01:45:27 | [Cails.Platform.Linux](https://www.nuget.org/packages/Cails.Platform.Linux) | 0.2.0 | Cails Contributors | Package Description |
| 2026-12-07 01:45:27 | [Cails.Platform.Mock](https://www.nuget.org/packages/Cails.Platform.Mock) | 0.2.0 | Cails Contributors | Package Description |
| 2026-12-07 01:45:28 | [Cails.Platform.Abstractions](https://www.nuget.org/packages/Cails.Platform.Abstractions) | 0.2.0 | Cails Contributors | Package Description |
| 2026-12-07 01:45:30 | [Cails.Cli](https://www.nuget.org/packages/Cails.Cli) | 0.2.0 | Cails Contributors | Package Description |
| 2026-12-07 01:45:31 | [Cails.Assets](https://www.nuget.org/packages/Cails.Assets) | 0.2.0 | Cails Contributors | Package Description |
| 2026-12-07 01:45:31 | [Cails.Core](https://www.nuget.org/packages/Cails.Core) | 0.2.0 | Cails Contributors | Package Description |
| 2026-12-07 01:45:32 | [Cails.Generators](https://www.nuget.org/packages/Cails.Generators) | 0.2.0 | Cails Contributors | Package Description |
| 2026-12-07 01:45:33 | [Cails.Platform.Windows](https://www.nuget.org/packages/Cails.Platform.Windows) | 0.2.0 | Cails Contributors | Package Description |
| 2026-12-07 01:45:33 | [Cails.Platform.MacOS](https://www.nuget.org/packages/Cails.Platform.MacOS) | 0.2.0 | Cails Contributors | Package Description |
| 2026-12-07 02:00:24 | [AlibabaCloud.SDK.AgentHITLData20260810](https://www.nuget.org/packages/AlibabaCloud.SDK.AgentHITLData20260810) | 1.0.0 | Alibaba Cloud | Alibaba Cloud AgentHITLData (20260810) SDK Library for .NET |
| 2026-12-07 02:12:44 | [SplashTheMusical.Layout.Sugiyama](https://www.nuget.org/packages/SplashTheMusical.Layout.Sugiyama) | 0.2.0-alpha | Ian Johnson | The layout sugiyama for SplashTheMusical: flowchart, state, class, ER and requi… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
