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

## Latest list — 2026-11-29 09:19 UTC

New packages created between 2026-11-29 08:19 UTC and 2026-11-29 09:19 UTC.

[Full CSV](data/new-nuget-packages-2026-11-29T09-19-47-624534Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-11-29 08:19:33 | [VpnHood.AppLogic.Stores.GalaxyStore.Core](https://www.nuget.org/packages/VpnHood.AppLogic.Stores.GalaxyStore.Core) | 9.1.881 | VpnHood.AppLogic.Stores.Galax… | Galaxy Store updates and in-app reviews for VpnHood apps, which any Galaxy Stor… |
| 2026-11-29 08:32:45 | [OneGTMLab.WebhookSignature](https://www.nuget.org/packages/OneGTMLab.WebhookSignature) | 1.0.0 | OneGTMLab | Offline check of webhook signatures you already hold: HMAC-SHA1 or HMAC-SHA256… |
| 2026-11-29 08:32:47 | [OneGTMLab.AnnualSavings](https://www.nuget.org/packages/OneGTMLab.AnnualSavings) | 1.0.0 | OneGTMLab | Annual versus monthly billing on the figures you enter: total cost each way ove… |
| 2026-11-29 08:33:22 | [Juice.Notifications.Providers.Telegram](https://www.nuget.org/packages/Juice.Notifications.Providers.Telegram) | 0.1.0 | Creatorflow.io | Juice Notifications Telegram channel: the Bot API provider, group and channel c… |
| 2026-11-29 08:33:27 | [Juice.Notifications.Admin](https://www.nuget.org/packages/Juice.Notifications.Admin) | 0.1.0 | Creatorflow.io | Juice Notifications admin API: the tenant-admin endpoints, for the service or a… |
| 2026-11-29 08:33:32 | [Juice.Notifications.Abstractions](https://www.nuget.org/packages/Juice.Notifications.Abstractions) | 0.1.0 | Creatorflow.io | Juice Notifications: a multi-tenant notification service for Juice products. |
| 2026-11-29 08:33:44 | [Juice.Notifications](https://www.nuget.org/packages/Juice.Notifications) | 0.1.0 | Creatorflow.io | Juice Notifications: a multi-tenant notification service for Juice products. |
| 2026-11-29 08:33:49 | [Juice.Notifications.Api.Contracts](https://www.nuget.org/packages/Juice.Notifications.Api.Contracts) | 0.1.0 | Creatorflow.io | Juice Notifications: a multi-tenant notification service for Juice products. |
| 2026-11-29 08:33:53 | [Juice.Notifications.Providers.Push](https://www.nuget.org/packages/Juice.Notifications.Providers.Push) | 0.1.0 | Creatorflow.io | Juice Notifications push: FCM, APNs and Web Push to the devices people's apps r… |
| 2026-11-29 08:33:55 | [Juice.Notifications.Providers.Chat](https://www.nuget.org/packages/Juice.Notifications.Providers.Chat) | 0.1.0 | Creatorflow.io | Juice Notifications chat providers: Slack (app and incoming webhooks, buttons,… |
| 2026-11-29 08:33:56 | [Juice.Notifications.Messaging](https://www.nuget.org/packages/Juice.Notifications.Messaging) | 0.1.0 | Creatorflow.io | Juice Notifications RabbitMQ intake: the NotificationRequested integration even… |
| 2026-11-29 08:33:56 | [Juice.Notifications.Api](https://www.nuget.org/packages/Juice.Notifications.Api) | 0.1.0 | Creatorflow.io | Juice Notifications API (/api/v1) and its wiring, for an ASP.NET Core host. |
| 2026-11-29 08:33:57 | [Juice.Notifications.Providers.Email](https://www.nuget.org/packages/Juice.Notifications.Providers.Email) | 0.1.0 | Creatorflow.io | Juice Notifications email providers: Amazon SES and SendGrid, with their bounce… |
| 2026-11-29 08:33:57 | [Juice.Notifications.Providers.Sms](https://www.nuget.org/packages/Juice.Notifications.Providers.Sms) | 0.1.0 | Creatorflow.io | Juice Notifications SMS: the sms channel and the Twilio provider, with delivery… |
| 2026-11-29 08:33:57 | [Juice.Notifications.EF](https://www.nuget.org/packages/Juice.Notifications.EF) | 0.1.0 | Creatorflow.io | Juice Notifications: a multi-tenant notification service for Juice products. |
| 2026-11-29 08:33:58 | [Juice.Notifications.Inbox](https://www.nuget.org/packages/Juice.Notifications.Inbox) | 0.1.0 | Creatorflow.io | Juice Notifications inbox: the signed-in person's inbox API and hub, for the se… |
| 2026-11-29 08:33:58 | [Juice.Notifications.EF.PostgreSQL](https://www.nuget.org/packages/Juice.Notifications.EF.PostgreSQL) | 0.1.0 | Creatorflow.io | Juice Notifications: a multi-tenant notification service for Juice products. |
| 2026-11-29 08:33:59 | [Juice.Notifications.Embedded](https://www.nuget.org/packages/Juice.Notifications.Embedded) | 0.1.0 | Creatorflow.io | Juice Notifications, embedded: the notification pipeline in a product's own hos… |
| 2026-11-29 08:44:53 | [Proxar.Analyzers.Tools](https://www.nuget.org/packages/Proxar.Analyzers.Tools) | 0.0.1 | Proxar | Analyzer |
| 2026-11-29 08:45:48 | [Proxar.Core](https://www.nuget.org/packages/Proxar.Core) | 0.0.1 | Proxar | 轻量、高性能的 .NET Actor 服务框架核心包。方法即协议，调用即通讯：编译时生成强类型代理，调用方法即完成 RPC，无需手写 Message 类和 H… |
| 2026-11-29 09:02:56 | [Net4x.Lib.Harmony](https://www.nuget.org/packages/Net4x.Lib.Harmony) | 2.4.2 | Andreas Pardeike | A general non-destructive patch library for .NET and Mono modules. |
| 2026-11-29 09:03:21 | [MG.BuildingBlock.Infra.CrossCutting.KeyCloak](https://www.nuget.org/packages/MG.BuildingBlock.Infra.CrossCutting.KeyCloak) | 0.0.61-alpha | MG | Keycloak Admin REST API and Authorization Services adapter for MG.BuildingBlock… |
| 2026-11-29 09:03:45 | [Lamina](https://www.nuget.org/packages/Lamina) | 0.1.0 | futurenanigans | Compile-time assembly scanning and decoration for Microsoft.Extensions.Dependen… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
