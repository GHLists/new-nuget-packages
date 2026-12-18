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

## Latest list — 2026-12-18 10:19 UTC

New packages created between 2026-12-18 09:21 UTC and 2026-12-18 10:19 UTC.

[Full CSV](data/new-nuget-packages-2026-12-18T10-19-47-429422Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-18 09:35:14 | [SkyCD.UI.Imaging](https://www.nuget.org/packages/SkyCD.UI.Imaging) | 0.1.3 | SkyCD contributors | SVG rendering and bitmap loading for Avalonia. |
| 2026-12-18 09:36:38 | [SSOJet](https://www.nuget.org/packages/SSOJet) | 0.1.0 | SSOJet | Official SSOJet SDK for .NET: Management API client (users, tenants, members, i… |
| 2026-12-18 09:36:38 | [SSOJet.AspNetCore](https://www.nuget.org/packages/SSOJet.AspNetCore) | 0.1.0 | SSOJet | SSOJet sign-in for ASP.NET Core: the built-in OpenID Connect handler configured… |
| 2026-12-18 09:37:02 | [Casper.Network.SDK.Scripting](https://www.nuget.org/packages/Casper.Network.SDK.Scripting) | 3.4.0 | make-software | Load Casper network settings and PEM keys from environment variables or .env fi… |
| 2026-12-18 09:38:01 | [SkyCD.Lookup.Twemoji](https://www.nuget.org/packages/SkyCD.Lookup.Twemoji) | 0.1.3 | SkyCD contributors | Lookup of Twemoji artwork by Unicode sequence or Iconify name. |
| 2026-12-18 09:40:54 | [Sevencat.RuleCraft](https://www.nuget.org/packages/Sevencat.RuleCraft) | 1.0.0 | sevencat | 可嵌入 .NET 8 应用的轻量级规则引擎（面向 WMS/计费场景）：JSON 规则图、决策表 FIRST/COLLECT、表达式节点（decimal 运算）… |
| 2026-12-18 09:41:50 | [SkyCD.UI.Localization](https://www.nuget.org/packages/SkyCD.UI.Localization) | 0.1.0 | SkyCD.UI.Localization | Localization services and Avalonia translation bindings. |
| 2026-12-18 09:43:34 | [SafeConverter](https://www.nuget.org/packages/SafeConverter) | 1.0.0 | 何镇汐 | 高性能类型转换库,用于安全的转换类型 |
| 2026-12-18 09:49:31 | [SkyCD.UI.Components](https://www.nuget.org/packages/SkyCD.UI.Components) | 0.1.0 | SkyCD.UI.Components | Reusable Avalonia controls, dialogs and theme for SkyCD. |
| 2026-12-18 09:54:29 | [MultiDns.Core](https://www.nuget.org/packages/MultiDns.Core) | 1.0.0 | MultiDns.Core | SSL 证书 DNS 验证用的解析商抽象。不引用 ASP.NET Core。 |
| 2026-12-18 09:54:51 | [MultiDns.Aliyun](https://www.nuget.org/packages/MultiDns.Aliyun) | 1.0.0 | MultiDns.Aliyun | 阿里云 DNS，供 SSL DNS 验证查询、添加、删除 TXT 和 CNAME。 |
| 2026-12-18 09:55:29 | [MultiDns.Cloudflare](https://www.nuget.org/packages/MultiDns.Cloudflare) | 1.0.0 | MultiDns.Cloudflare | Cloudflare DNS，API Token 与 Global API Key 两种登录。 |
| 2026-12-18 09:55:43 | [MultiDns.Com35](https://www.nuget.org/packages/MultiDns.Com35) | 1.0.0 | MultiDns.Com35 | 35互联 DNS。接口路径与参数同其域名文档，主机为 api.35.cn。 |
| 2026-12-18 09:55:56 | [MultiDns.HuaweiCloud](https://www.nuget.org/packages/MultiDns.HuaweiCloud) | 1.0.0 | MultiDns.HuaweiCloud | 华为云 DNS，Access Key 与 IAM 用户名密码两种登录。 |
| 2026-12-18 09:56:08 | [MultiDns.NameSilo](https://www.nuget.org/packages/MultiDns.NameSilo) | 1.0.0 | MultiDns.NameSilo | NameSilo DNS，一枚 API Key。 |
| 2026-12-18 09:56:28 | [MultiDns.TencentDnsPod](https://www.nuget.org/packages/MultiDns.TencentDnsPod) | 1.0.0 | MultiDns.TencentDnsPod | 腾讯云 DNSPod 新接口与旧 login_token，供 SSL DNS 验证。 |
| 2026-12-18 09:56:40 | [MultiDns.WestCn](https://www.nuget.org/packages/MultiDns.WestCn) | 1.0.0 | MultiDns.WestCn | 西部数码 DNS。API 密码与 API Key 分属两套官方接口。 |
| 2026-12-18 10:01:20 | [JetLang.Runtime](https://www.nuget.org/packages/JetLang.Runtime) | 0.4.0 | Hans Binderup | Jet runtime for .NET: load and evaluate readable, CEL-like rules written in JSO… |
| 2026-12-18 10:08:37 | [DTOMaker.MemBlox2.Runtime](https://www.nuget.org/packages/DTOMaker.MemBlox2.Runtime) | 1.0.0 | DataFac Contributors | Runtime types for generated entities |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
