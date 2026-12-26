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

## Latest list — 2026-12-26 01:20 UTC

New packages created between 2026-12-26 00:20 UTC and 2026-12-26 01:20 UTC.

[Full CSV](data/new-nuget-packages-2026-12-26T01-20-48-976367Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-26 00:31:36 | [MobileConcept.Core.Toolkit](https://www.nuget.org/packages/MobileConcept.Core.Toolkit) | 1.0.0 | Paulin Laroche | UI building blocks for .NET MAUI 11 (iOS + Android) built on public MAUI APIs o… |
| 2026-12-26 00:41:42 | [SteckWerk.Baseplate](https://www.nuget.org/packages/SteckWerk.Baseplate) | 0.1.2 | Julian Richter | A lightweight, dependency-free .NET class library providing shared domain model… |
| 2026-12-26 00:43:38 | [Sidub.Platform.Compliance](https://www.nuget.org/packages/Sidub.Platform.Compliance) | 2.7.1 | Sidub Inc. | Package Description |
| 2026-12-26 00:43:40 | [Sidub.Platform.Compliance.Payments](https://www.nuget.org/packages/Sidub.Platform.Compliance.Payments) | 2.7.1 | Sidub Inc. | Package Description |
| 2026-12-26 00:43:47 | [Sidub.Platform.Conversations](https://www.nuget.org/packages/Sidub.Platform.Conversations) | 2.7.1 | Sidub Inc. | Package Description |
| 2026-12-26 00:43:51 | [MobileConcept.Core.FCMPushNotifications](https://www.nuget.org/packages/MobileConcept.Core.FCMPushNotifications) | 1.0.0 | Paulin Laroche | Native FCM push notifications for .NET MAUI (iOS + Android), with backend-agnos… |
| 2026-12-26 00:57:41 | [PaymentProviders.Api.DLocal](https://www.nuget.org/packages/PaymentProviders.Api.DLocal) | 1.0.0 | Roman Lytvyn | .NET client for the dLocal Payins and Payouts APIs |
| 2026-12-26 01:03:54 | [PaymentProviders.Api.Flutterwave](https://www.nuget.org/packages/PaymentProviders.Api.Flutterwave) | 1.0.0 | Roman Lytvyn | .NET client for the Flutterwave v3 API |
| 2026-12-26 01:06:10 | [NoctlyUI.Blazor](https://www.nuget.org/packages/NoctlyUI.Blazor) | 1.0.4 | Noctly UI | Free Blazor components for AI chat interfaces: chat bubbles, streaming text, pr… |
| 2026-12-26 01:10:20 | [PaymentProviders.Api.Mangopay](https://www.nuget.org/packages/PaymentProviders.Api.Mangopay) | 1.0.0 | Roman Lytvyn | .NET client for the Mangopay API |
| 2026-12-26 01:13:53 | [WASU.Plugin.MCP.Host](https://www.nuget.org/packages/WASU.Plugin.MCP.Host) | 26.1226.9 | WASU.Plugin.MCP.Host | Package Description |
| 2026-12-26 01:15:52 | [PaymentProviders.Api.MercadoPago](https://www.nuget.org/packages/PaymentProviders.Api.MercadoPago) | 1.0.0 | Roman Lytvyn | .NET client for the Mercado Pago API |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
