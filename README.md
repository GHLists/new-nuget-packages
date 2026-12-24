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

## Latest list — 2026-12-24 06:22 UTC

New packages created between 2026-12-24 05:22 UTC and 2026-12-24 06:22 UTC.

[Full CSV](data/new-nuget-packages-2026-12-24T06-22-31-686553Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-24 05:28:30 | [Symtech.Observability](https://www.nuget.org/packages/Symtech.Observability) | 1.0.0 | Symtech | Standard Application Insights observability, SmartTelemetryProcessor, and cost-… |
| 2026-12-24 05:30:05 | [DigitalGulag.Contracts](https://www.nuget.org/packages/DigitalGulag.Contracts) | 0.1.0 | yaxz67 | Unified StreamJsonRpc contract (IService), DTOs, enums, and error codes for com… |
| 2026-12-24 05:30:37 | [RedBird.Backends.Breakpoints](https://www.nuget.org/packages/RedBird.Backends.Breakpoints) | 2.0.0 | Viktor Legodzinski | Function detours for RedBird through a vectored exception handler (VEH) and sof… |
| 2026-12-24 05:36:03 | [Fotile.MessageCenter.SDK](https://www.nuget.org/packages/Fotile.MessageCenter.SDK) | 3.0.1 | FOTILE | 通用消息中台客户端，支持企业微信、钉钉、飞书、微信公众号、邮件、短信、消息提交、查询、按请求编号回查和回调签名校验。 |
| 2026-12-24 05:50:01 | [KotoText](https://www.nuget.org/packages/KotoText) | 0.1.0 | eZaKaMihS | Pure C# text layout and editing kernel for .NET 10, built for custom game engin… |
| 2026-12-24 06:12:51 | [UMBFY.Umbraco.Hub](https://www.nuget.org/packages/UMBFY.Umbraco.Hub) | 1.0.0 | krishparmar,UMBFY | UMBFY Hub is the shared Umbraco backoffice home for UMBFY packages. It discover… |
| 2026-12-24 06:12:59 | [HKW.Localization](https://www.nuget.org/packages/HKW.Localization) | 0.1.0 | HKW | A lightweight, zero-reflection, strongly-typed modular localization runtime and… |
| 2026-12-24 06:13:01 | [HKW.Localization.Avalonia](https://www.nuget.org/packages/HKW.Localization.Avalonia) | 0.1.0 | HKW | Avalonia UI bindings, markup extensions, RTL FlowDirection and hot-reload integ… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
