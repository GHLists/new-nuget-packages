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

## Latest list — 2026-12-26 02:22 UTC

New packages created between 2026-12-26 01:20 UTC and 2026-12-26 02:22 UTC.

[Full CSV](data/new-nuget-packages-2026-12-26T02-22-24-065286Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-26 01:25:11 | [Tralys.Networking.WebSockets](https://www.nuget.org/packages/Tralys.Networking.WebSockets) | 0.1.0 | Tralys.Networking contributors | Tralys.Networking over WebSockets: browsers reach the same server, behind a pro… |
| 2026-12-26 01:25:12 | [Tralys.Networking](https://www.nuget.org/packages/Tralys.Networking) | 0.1.0 | Tralys.Networking contributors | A managed game transport that follows QUIC: one reliable ordered stream of mess… |
| 2026-12-26 01:25:13 | [Tralys.Networking.Testing](https://www.nuget.org/packages/Tralys.Networking.Testing) | 0.1.0 | Tralys.Networking contributors | A simulated network for Tralys.Networking: whole servers and clients in one pro… |
| 2026-12-26 01:36:22 | [PocketTSQL](https://www.nuget.org/packages/PocketTSQL) | 0.1.0 | PocketTSQL contributors | Start a local T-SQL database for SQL Server driver and EF Core integration test… |
| 2026-12-26 01:37:20 | [PaymentProviders.Api.Nuvei](https://www.nuget.org/packages/PaymentProviders.Api.Nuvei) | 1.0.0 | Roman Lytvyn | .NET client for the Nuvei REST API |
| 2026-12-26 01:42:46 | [PaymentProviders.Api.Paystack](https://www.nuget.org/packages/PaymentProviders.Api.Paystack) | 1.0.0 | Roman Lytvyn | .NET client for the Paystack API |
| 2026-12-26 01:50:19 | [PaymentProviders.Api.Przelewy24](https://www.nuget.org/packages/PaymentProviders.Api.Przelewy24) | 1.0.0 | Roman Lytvyn | .NET client for the Przelewy24 payment API |
| 2026-12-26 01:56:33 | [PaymentProviders.Api.Razorpay](https://www.nuget.org/packages/PaymentProviders.Api.Razorpay) | 1.0.0 | Roman Lytvyn | .NET client for the Razorpay API |
| 2026-12-26 02:02:15 | [PaymentProviders.Api.Revolut](https://www.nuget.org/packages/PaymentProviders.Api.Revolut) | 1.0.0 | Roman Lytvyn | .NET client for the Revolut Merchant API |
| 2026-12-26 02:08:24 | [PaymentProviders.Api.Trustly](https://www.nuget.org/packages/PaymentProviders.Api.Trustly) | 1.0.0 | Roman Lytvyn | .NET client for the Trustly open banking payment API |
| 2026-12-26 02:10:25 | [TouchSuite.RawInput](https://www.nuget.org/packages/TouchSuite.RawInput) | 0.1.0 | PrefacedCorg | Windows RawInput / HID 触摸、手写笔、鼠标与键盘输入封装库，支持 .NET Framework 4.6.2、.NET 6 与 .NET… |
| 2026-12-26 02:14:17 | [PaymentProviders.Api.TrueLayer](https://www.nuget.org/packages/PaymentProviders.Api.TrueLayer) | 1.0.0 | Roman Lytvyn | .NET client for the TrueLayer Payments API v3 |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
