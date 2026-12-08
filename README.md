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

## Latest list — 2026-12-08 10:18 UTC

New packages created between 2026-12-08 09:20 UTC and 2026-12-08 10:18 UTC.

[Full CSV](data/new-nuget-packages-2026-12-08T10-18-48-367402Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-08 09:21:25 | [TenonAdmin.Alerting.Webhook](https://www.nuget.org/packages/TenonAdmin.Alerting.Webhook) | 0.8.2 | huguodong | TenonAdmin 群机器人告警可选包:纯 BCL 实现 IAlertSink，支持企业微信、钉钉（HMAC-SHA256 加签）与飞书（HMAC-SHA2… |
| 2026-12-08 09:21:26 | [TenonAdmin.Storage.S3](https://www.nuget.org/packages/TenonAdmin.Storage.S3) | 0.8.2 | huguodong | TenonAdmin S3 兼容对象存储可选包:纯 BCL HttpClient + AWS SigV4 实现 IFileStorage 与 IS3FileP… |
| 2026-12-08 09:21:29 | [TenonAdmin.Auth.Feishu](https://www.nuget.org/packages/TenonAdmin.Auth.Feishu) | 0.8.2 | huguodong | TenonAdmin 飞书登录可选包:实现 IExternalAuthProvider(飞书 OAuth2 授权码登录),裸 HttpClient 对接飞书开… |
| 2026-12-08 09:21:29 | [TenonAdmin.Sms](https://www.nuget.org/packages/TenonAdmin.Sms) | 0.8.2 | huguodong | TenonAdmin 短信发送可选包：纯 BCL 实现 ISmsSender（阿里云 V3 ACS3-HMAC-SHA256 / 腾讯云 V3 TC3-HMA… |
| 2026-12-08 09:21:31 | [TenonAdmin.Observability.OpenTelemetry](https://www.nuget.org/packages/TenonAdmin.Observability.OpenTelemetry) | 0.8.2 | huguodong | TenonAdmin OpenTelemetry 可观测性可选卫星包：基于原生 ActivitySource / Meter 一键导出 ASP.NET Cor… |
| 2026-12-08 09:22:48 | [Reeve.PluginObservation](https://www.nuget.org/packages/Reeve.PluginObservation) | 1.4.0 | grzonu | Plugin observation capture and replay for Reeve: the records and checkpoints th… |
| 2026-12-08 09:22:49 | [Reeve.PluginPackaging](https://www.nuget.org/packages/Reeve.PluginPackaging) | 1.4.0 | grzonu | The plugin packaging contract of Reeve: the build digest, the signed layer form… |
| 2026-12-08 09:22:50 | [Reeve.PluginDeployment](https://www.nuget.org/packages/Reeve.PluginDeployment) | 1.4.0 | grzonu | Sidecar deployment declarations of Reeve plugins: parsing, validation and rende… |
| 2026-12-08 09:22:51 | [Reeve.PluginTemplate](https://www.nuget.org/packages/Reeve.PluginTemplate) | 1.4.0 | grzonu | The dotnet new template for a Reeve plugin: an Input, Output, Trigger, Block or… |
| 2026-12-08 09:26:50 | [Bobr](https://www.nuget.org/packages/Bobr) | 0.0.1 | bobr | bobr is an open-source control plane for AI calls. This is a placeholder that r… |
| 2026-12-08 09:26:53 | [CoreLabs.Cqrs](https://www.nuget.org/packages/CoreLabs.Cqrs) | 1.0.0 | CoreLabs | Lightweight in-process CQRS dispatcher (mediator) for .NET: commands, queries a… |
| 2026-12-08 09:27:29 | [AltiKare.Jurassic](https://www.nuget.org/packages/AltiKare.Jurassic) | 4.0.0 | Paul Bartrum | A .NET library to parse and execute JavaScript code. Fork of Jurassic (https://… |
| 2026-12-08 09:35:22 | [NetJs.Microsoft.Extensions.Configuration.Binder](https://www.nuget.org/packages/NetJs.Microsoft.Extensions.Configuration.Binder) | 1.0.13 | Samson A. | Provides the functionality to bind an object to data in configuration providers… |
| 2026-12-08 09:51:43 | [buben.firstpackage](https://www.nuget.org/packages/buben.firstpackage) | 1.0.0 | MyFirstPackage | Package Description |
| 2026-12-08 09:59:00 | [Plexon](https://www.nuget.org/packages/Plexon) | 0.0.1 | Hellenic Development | A client for the Plexon API, every route a key can call: chat with tools, web s… |
| 2026-12-08 10:01:53 | [SerenaMcpProxy](https://www.nuget.org/packages/SerenaMcpProxy) | 0.1.0 | usikpavel | MCP proxy and instance manager for the Serena .NET code agent: one Serena insta… |
| 2026-12-08 10:07:04 | [Ryuji.App.Core](https://www.nuget.org/packages/Ryuji.App.Core) | 0.2.3 | Ryuji.App.Core | Package Description |
| 2026-12-08 10:07:41 | [AppsFlyer.Maui.Bindings.Android](https://www.nuget.org/packages/AppsFlyer.Maui.Bindings.Android) | 7.1.0 | AppsFlyer | Internal Android bindings for AppsFlyer.Maui (shim AAR). |
| 2026-12-08 10:07:43 | [AppsFlyer.Maui](https://www.nuget.org/packages/AppsFlyer.Maui) | 7.1.0 | AppsFlyer | AppsFlyer SDK for .NET MAUI (Android and iOS) via the SDK 7 RPC bridge. |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
