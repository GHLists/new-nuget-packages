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

## Latest list — 2026-12-25 01:20 UTC

New packages created between 2026-12-25 00:21 UTC and 2026-12-25 01:20 UTC.

[Full CSV](data/new-nuget-packages-2026-12-25T01-20-43-870692Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-25 00:36:57 | [Wolfe.Toolbox](https://www.nuget.org/packages/Wolfe.Toolbox) | 0.1.0 | Tom Wolfe | Small building blocks shared between projects. |
| 2026-12-25 00:37:35 | [PipeEx.ResultChaining](https://www.nuget.org/packages/PipeEx.ResultChaining) | 0.1.0 | Timon Krebs | Railway oriented chaining of methods that can succeed or fail, without exceptio… |
| 2026-12-25 00:43:12 | [GoNet.Modules.Helm.Kube](https://www.nuget.org/packages/GoNet.Modules.Helm.Kube) | 3.19.0.1 | Roman Lytvyn | Helm cluster access for .NET: resource lists, create/update/delete with three-w… |
| 2026-12-25 00:48:44 | [GoNet.Modules.Helm.Actions](https://www.nuget.org/packages/GoNet.Modules.Helm.Actions) | 3.19.0.1 | Roman Lytvyn | Helm release operations for .NET: install, upgrade, rollback, uninstall, list,… |
| 2026-12-25 00:55:26 | [TKWF.Ext.SmsCode.Abstractions](https://www.nuget.org/packages/TKWF.Ext.SmsCode.Abstractions) | 0.1.0 | LoongBa.cn 龙爸出品 | TKWF 短信验证码契约抽象（SmsCode.Abstractions——ISmsCodeService / ISmsSender / SmsMessage… |
| 2026-12-25 00:55:31 | [TKWF.Sms.Abstractions](https://www.nuget.org/packages/TKWF.Sms.Abstractions) | 0.1.0 | LoongBa.cn 龙爸出品 | TKWF 短信投递契约抽象：ISmsTransport / SmsDispatchRequest / 回执 / 类型化异常 / 手机号 E.164 归一化——… |
| 2026-12-25 00:55:31 | [TKWF.Sms.Aliyun](https://www.nuget.org/packages/TKWF.Sms.Aliyun) | 0.1.0 | LoongBa.cn 龙爸出品 | TKWF 阿里云短信提供方：ACS3-HMAC-SHA256（V3）请求签名 + SendSms(2017-05-25) + 模板/参数映射——零第三方 SD… |
| 2026-12-25 00:55:32 | [TKWF.Sms.TencentCloud](https://www.nuget.org/packages/TKWF.Sms.TencentCloud) | 0.1.0 | LoongBa.cn 龙爸出品 | TKWF 腾讯云短信提供方：TC3-HMAC-SHA256 请求签名 + SendSms(2021-01-11) + 模板/参数映射——零第三方 SDK（纯… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
