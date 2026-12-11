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

## Latest list — 2026-12-11 02:19 UTC

New packages created between 2026-12-11 01:18 UTC and 2026-12-11 02:19 UTC.

[Full CSV](data/new-nuget-packages-2026-12-11T02-19-05-411507Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-11 01:28:09 | [apim-local](https://www.nuget.org/packages/apim-local) | 0.3.0 | Josh Garverick | A local Azure API Management gateway that runs policies from APIOps artifacts,… |
| 2026-12-11 01:42:02 | [MetaFrm.Config.AppsettingsJsonFactoryConfig.net11.0](https://www.nuget.org/packages/MetaFrm.Config.AppsettingsJsonFactoryConfig.net11.0) | 11.0.1 | dsun | Meta Framework (Multi platform & Meta management) |
| 2026-12-11 01:47:42 | [MetaFrm.Database.Adapter.net11.0](https://www.nuget.org/packages/MetaFrm.Database.Adapter.net11.0) | 11.0.1 | dsun | Meta Framework (Multi platform & Meta management) |
| 2026-12-11 01:48:47 | [MASS4.Localization.Data.Locales](https://www.nuget.org/packages/MASS4.Localization.Data.Locales) | 1.0.0 | Bruno Massa | Pinned CLDR locale-parent and likely-subtag data for MASS4.Localization fallbac… |
| 2026-12-11 01:54:06 | [ZL.IotEngine.OpcUa](https://www.nuget.org/packages/ZL.IotEngine.OpcUa) | 3.0.0 | UseThink | ZL.IotEngine 的可选 OPC UA 服务端包。把 OPC UA Server（OPCFoundation.NetStandard.Opc.Ua.S… |
| 2026-12-11 01:54:44 | [LHR.ADUser](https://www.nuget.org/packages/LHR.ADUser) | 1.0.0 | lhrbu | Active Directory 用户资料查询库。基于全局编录（Global Catalog）与 Windows SSPI 免密认证，支持按 Windows… |
| 2026-12-11 01:55:08 | [ZL.IotHub.Testing](https://www.nuget.org/packages/ZL.IotHub.Testing) | 3.0.0 | UseThink | ZL.IotHub 测试替身（开发依赖）：进程内 VirtualPlc + `virtual` 协议插件，用于业务逻辑单测/示例零外部依赖。不连接真实 PLC… |
| 2026-12-11 01:55:23 | [ZL.IotHub.Tools.Probe](https://www.nuget.org/packages/ZL.IotHub.Tools.Probe) | 3.0.0 | UseThink | ZL.IotHub 进场前自检 CLI：离线校验点表 + 活体逐点探测；默认只读，写读回需显式 --allow-write + --write-tags。输出… |
| 2026-12-11 01:55:50 | [MetaFrm.Database.MSSQL.net11.0](https://www.nuget.org/packages/MetaFrm.Database.MSSQL.net11.0) | 11.0.1 | dsun | Meta Framework (Multi platform & Meta management) |
| 2026-12-11 02:01:15 | [MetaFrm.Service.DefaultService.net11.0](https://www.nuget.org/packages/MetaFrm.Service.DefaultService.net11.0) | 11.0.1 | dsun | Meta Framework (Multi platform & Meta management) |
| 2026-12-11 02:02:13 | [M.Simple.Pinyin](https://www.nuget.org/packages/M.Simple.Pinyin) | 1.0.0.2 | Mr.Sunny | Offline Chinese pinyin, initials and phrase matching without third-party runtim… |
| 2026-12-11 02:11:28 | [Kommander.Simulation](https://www.nuget.org/packages/Kommander.Simulation) | 1.16.3 | Andres Gutierrez | Deterministic simulation testing primitives for Kommander: virtual time, a simu… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
