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

## Latest list — 2026-12-20 03:21 UTC

New packages created between 2026-12-20 02:19 UTC and 2026-12-20 03:21 UTC.

[Full CSV](data/new-nuget-packages-2026-12-20T03-21-00-454758Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-20 02:44:22 | [Linthing.NxSlen.Core](https://www.nuget.org/packages/Linthing.NxSlen.Core) | 4.1.2026.1220 | Linthing.Net | NetCore 基础组件（仅 BCL 核心，适用于控制台/Worker/Web 等任意宿主） |
| 2026-12-20 02:44:32 | [Linthing.NxSlen.AspNetCore](https://www.nuget.org/packages/Linthing.NxSlen.AspNetCore) | 4.1.2026.1220 | Linthing.Net | NetCore 基础组件 ASP.NET Core 适配层（中间件、限流、RealIp 等） |
| 2026-12-20 02:44:54 | [Linthing.NxSlen.Dict](https://www.nuget.org/packages/Linthing.NxSlen.Dict) | 1.0.2026.1220 | Linthing.Net | Linthing 离线词典数据资源包（PinYin 类别），供 Linthing.NxSlen 拼音方案按需引用；词典数据基于 CC-CEDICT（CC-BY… |
| 2026-12-20 03:09:54 | [I-Synergy.Framework.MasterData](https://www.nuget.org/packages/I-Synergy.Framework.MasterData) | 2026.11220.10243 | Ismail Hassani | I-Synergy Framework master data: countries, currencies, continents and cultures… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
