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

## Latest list — 2026-12-18 04:19 UTC

New packages created between 2026-12-18 03:20 UTC and 2026-12-18 04:19 UTC.

[Full CSV](data/new-nuget-packages-2026-12-18T04-19-24-62404Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-18 03:34:07 | [NeoPRIME.GameTools](https://www.nuget.org/packages/NeoPRIME.GameTools) | 1.0.0 | NeoPRIME | Game utilities for instructional use. |
| 2026-12-18 03:36:24 | [Biglup.TwdiwVerify](https://www.nuget.org/packages/Biglup.TwdiwVerify) | 0.1.0 | Biglup Labs | Offline verifier for Taiwan Digital Identity Wallet (TWDIW) credentials, presen… |
| 2026-12-18 03:55:49 | [PC.Stripe.iOS.TapToPay.Binding](https://www.nuget.org/packages/PC.Stripe.iOS.TapToPay.Binding) | 2.0.0 | Pirate Chicken | Stripe Tap to Pay on iPhone for .NET MAUI iOS apps: a .NET for iOS binding of S… |
| 2026-12-18 03:55:51 | [PC.Stripe.iOS.PaymentSheet.Binding](https://www.nuget.org/packages/PC.Stripe.iOS.PaymentSheet.Binding) | 2.0.0 | Pirate Chicken | Stripe PaymentSheet for .NET MAUI iOS apps: a .NET for iOS binding of stripe-io… |
| 2026-12-18 03:55:53 | [OpenRobot.Edge.Plugin.Abstractions](https://www.nuget.org/packages/OpenRobot.Edge.Plugin.Abstractions) | 0.1.0 | OpenRobot | 边缘端应用插件纯契约：清单、插件入口、配置/记录/事件/控制/日志/决策等接口。不依赖 AppSdk。 |
| 2026-12-18 03:56:16 | [OpenRobot.Edge.Plugin.AppSdk](https://www.nuget.org/packages/OpenRobot.Edge.Plugin.AppSdk) | 0.1.0 | OpenRobot | AppSdk 应用插件适配层：配置、记录、事件、控制、日志、指标等契约的 AppSdk 实现与 AddEdgePluginHost 注册入口。 |
| 2026-12-18 03:56:40 | [OpenRobot.Edge.Plugin.Cli](https://www.nuget.org/packages/OpenRobot.Edge.Plugin.Cli) | 0.1.0 | OpenRobot | 边缘端应用插件本地开发/部署工具：按 appsettings 的 GUID + 版本从 RemoteAPI 还原插件到应用 lib/ 并校验。 |
| 2026-12-18 03:56:53 | [OpenRobot.Edge.Plugin.Host](https://www.nuget.org/packages/OpenRobot.Edge.Plugin.Host) | 0.1.0 | OpenRobot | 边缘端应用插件通用宿主：manifest 读取、GUID/版本锁定校验、AssemblyLoadContext 加载、目录与诊断。 |
| 2026-12-18 04:00:57 | [PC.Stripe.Android.PaymentSheet.Binding](https://www.nuget.org/packages/PC.Stripe.Android.PaymentSheet.Binding) | 2.0.0 | Pirate Chicken | A .NET for Android binding for presenting the Stripe PaymentSheet. |
| 2026-12-18 04:01:00 | [PC.Stripe.Android.TapToPay.Binding](https://www.nuget.org/packages/PC.Stripe.Android.TapToPay.Binding) | 2.0.0 | Pirate Chicken | A .NET for Android binding for collecting Tap to Pay payments with Stripe Termi… |
| 2026-12-18 04:06:34 | [KmipKit.AspNetCore](https://www.nuget.org/packages/KmipKit.AspNetCore) | 1.1.0 | The KMIPKit contributors | KmipKit in ASP.NET Core: the options from configuration, a pool of connections,… |
| 2026-12-18 04:10:34 | [Chd.Scada](https://www.nuget.org/packages/Chd.Scada) | 0.1.0 | Mehmet Yoldaş, CHD Team | Industrial PLC and scale communications for .NET 10: OPC UA, Modbus TCP/RTU, Si… |
| 2026-12-18 04:10:35 | [Chd.Scada.Alerts](https://www.nuget.org/packages/Chd.Scada.Alerts) | 0.1.0 | Mehmet Yoldaş, CHD Team | ISA-18.2 alarm evaluation, hysteresis, on/off delay, and email or webhook notif… |
| 2026-12-18 04:10:38 | [Chd.Scada.History](https://www.nuget.org/packages/Chd.Scada.History) | 0.1.0 | Mehmet Yoldaş, CHD Team | Bounded tag-history buffer, TimescaleDB binary COPY writer, and parameterized t… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
