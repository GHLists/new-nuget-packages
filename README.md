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

## Latest list — 2026-11-29 02:19 UTC

New packages created between 2026-11-29 01:21 UTC and 2026-11-29 02:19 UTC.

[Full CSV](data/new-nuget-packages-2026-11-29T02-19-11-76498Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-11-29 01:26:19 | [LicenseLock](https://www.nuget.org/packages/LicenseLock) | 0.1.1 | Ahmed Mohamed | Detects NuGet package license changes between restores. init records the licens… |
| 2026-11-29 01:27:15 | [Ranvier.Dag](https://www.nuget.org/packages/Ranvier.Dag) | 0.1.0 | shayanhabibi | Bounded incremental Merkle computation graphs on Ranvier.MemoTable: reflection-… |
| 2026-11-29 01:27:16 | [Ranvier.Dag.Traced](https://www.nuget.org/packages/Ranvier.Dag.Traced) | 0.1.0 | shayanhabibi | The traced build of Ranvier.Dag: bounded incremental Merkle computation graphs… |
| 2026-11-29 01:30:16 | [RDCore.Runtime.Hosting](https://www.nuget.org/packages/RDCore.Runtime.Hosting) | 0.2.8-alpha | 9562-7303 Québec inc. | What a host runs an RD-VBA program with: the composition rdc compose wrote, loa… |
| 2026-11-29 01:32:12 | [FlowHealthRepairCenter](https://www.nuget.org/packages/FlowHealthRepairCenter) | 1.2026.11.11 | Abhishek Bhansali | By Abhishek Bhansali, 365solution (www.365solution.dk). XrmToolBox tool for Pow… |
| 2026-11-29 01:46:26 | [TKWF.Ext.AuditLogging.Abstractions](https://www.nuget.org/packages/TKWF.Ext.AuditLogging.Abstractions) | 0.2.2 | LoongBa.cn 龙爸出品 | TKWF 扩展抽象：审计契约（业务事实审计门面 + 脱敏/失败信号/访问策略 + 事件载荷 + 业务审计查询）——依赖倒置（ADR48 D7），消费方只引契约包 |
| 2026-11-29 01:52:45 | [Eternet.Connected.Contracts](https://www.nuget.org/packages/Eternet.Connected.Contracts) | 1.0.0 | Eternet.Connected.Contracts | HTTP and OData contracts for Eternet Connected CPE provisioning, observed deplo… |
| 2026-11-29 01:58:04 | [TKWF.Ext.Captcha](https://www.nuget.org/packages/TKWF.Ext.Captcha) | 0.1.0 | LoongBa.cn 龙爸出品 | TKWF 扩展：人机验证（Captcha）——ICaptchaProvider SPI + 本地图形 Provider（v1 SVG 零第三方依赖）+ 挑战门… |
| 2026-11-29 01:58:05 | [TKWF.Ext.Captcha.Abstractions](https://www.nuget.org/packages/TKWF.Ext.Captcha.Abstractions) | 0.1.0 | LoongBa.cn 龙爸出品 | TKWF 人机验证契约抽象（Captcha.Abstractions——ICaptchaProvider / ICaptchaService / Captch… |
| 2026-11-29 01:58:12 | [TKWF.Ext.SmsCode](https://www.nuget.org/packages/TKWF.Ext.SmsCode) | 0.1.0 | LoongBa.cn 龙爸出品 | TKWF 扩展：短信验证码引擎（手机号持有权验证）——发送/校验/频控/落库/场景注册表/CAPTCHA 门禁内联（M3）——Subject 不透明键控 +… |
| 2026-11-29 02:02:44 | [OneGTMLab.LinkAuthorityBands](https://www.nuget.org/packages/OneGTMLab.LinkAuthorityBands) | 1.0.0 | OneGTMLab | Group linking domains into authority bands from a CSV of domain and authority s… |
| 2026-11-29 02:02:46 | [OneGTMLab.SqlAcceptance](https://www.nuget.org/packages/OneGTMLab.SqlAcceptance) | 1.0.0 | OneGTMLab | Sales acceptance of marketing handed leads from a CSV: accepted, rejected and p… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
