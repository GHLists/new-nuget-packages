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

## Latest list — 2026-12-29 06:19 UTC

New packages created between 2026-12-29 05:21 UTC and 2026-12-29 06:19 UTC.

[Full CSV](data/new-nuget-packages-2026-12-29T06-19-33-363464Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-29 05:34:52 | [Masmgr.GitCli](https://www.nuget.org/packages/Masmgr.GitCli) | 0.1.0 | Masaki Ikeda | Run Git from C# with synchronous and asynchronous APIs for status, history, dif… |
| 2026-12-29 05:37:56 | [CnAddressParser](https://www.nuget.org/packages/CnAddressParser) | 0.2.0 | whynpc9 | 离线解析中文收件地址、联系人、电话、邮编及行政区划代码。纯 C#，内置 CRF 模型和区划表。 |
| 2026-12-29 05:46:10 | [Hmz.Core.FeatureFlags.Abstractions](https://www.nuget.org/packages/Hmz.Core.FeatureFlags.Abstractions) | 0.1.0 | Hmz | Pure contracts for Hmz generic multi-tenant feature flags, kill switches, workf… |
| 2026-12-29 05:46:18 | [Hmz.Core.FeatureFlags](https://www.nuget.org/packages/Hmz.Core.FeatureFlags) | 0.1.0 | Hmz | Lock-free multi-tenant feature flag engine for Hmz services: 9-tier determinist… |
| 2026-12-29 05:46:20 | [Hmz.Core.FeatureFlags.OpenFeature](https://www.nuget.org/packages/Hmz.Core.FeatureFlags.OpenFeature) | 0.1.0 | Hmz | CNCF OpenFeature SDK adapter bridging IFeatureClient / MultiProvider into Hmz.C… |
| 2026-12-29 06:01:58 | [HoujinBangou](https://www.nuget.org/packages/HoujinBangou) | 0.2.0 | k14a | 国税庁 法人番号システム Web-API (Ver.4) と一括ダウンロードファイルを扱う .NET ライブラリ（非公式） / Unofficial .NET… |
| 2026-12-29 06:01:59 | [HoujinBangou.Cli](https://www.nuget.org/packages/HoujinBangou.Cli) | 0.2.0 | k14a | 国税庁 法人番号システム Web-API と一括ダウンロードファイルから法人の情報を取り出し、JSON / CSV / TSV で出力するコマンド houji… |
| 2026-12-29 06:06:47 | [Tasselli.Workflows.AspNetCore](https://www.nuget.org/packages/Tasselli.Workflows.AspNetCore) | 0.40.0 | fabricators | HTTP routes for workflows drawn at run time: what an editor can offer, drafts w… |
| 2026-12-29 06:06:49 | [Tasselli.Workflows.EntityFrameworkCore](https://www.nuget.org/packages/Tasselli.Workflows.EntityFrameworkCore) | 0.40.0 | fabricators | EF Core storage and moves for workflows drawn at run time: the kinds a host dec… |
| 2026-12-29 06:06:56 | [Tasselli.Tenancy.Rows.EntityFrameworkCore](https://www.nuget.org/packages/Tasselli.Tenancy.Rows.EntityFrameworkCore) | 0.40.0 | fabricators | Rows of many tenants in one database: a query filter, a check of every save and… |
| 2026-12-29 06:06:56 | [Tasselli.Recovery](https://www.nuget.org/packages/Tasselli.Recovery) | 0.40.0 | fabricators | Recovery after a restore: the runner of the recovery steps, a health check of t… |
| 2026-12-29 06:06:57 | [Tasselli.Workflows](https://www.nuget.org/packages/Tasselli.Workflows) | 0.40.0 | fabricators | Workflows drawn at run time: the definition of states and transitions, its vali… |
| 2026-12-29 06:06:59 | [Tasselli.Recovery.EntityFrameworkCore](https://www.nuget.org/packages/Tasselli.Recovery.EntityFrameworkCore) | 0.40.0 | fabricators | The state of a recovery after a restore in the restored database, the start che… |
| 2026-12-29 06:07:05 | [Tasselli.Tenancy.Catalog.EntityFrameworkCore](https://www.nuget.org/packages/Tasselli.Tenancy.Catalog.EntityFrameworkCore) | 0.40.0 | fabricators | A database for each tenant: the catalog in the account database, the router ove… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
