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

## Latest list — 2026-12-28 03:21 UTC

New packages created between 2026-12-28 02:23 UTC and 2026-12-28 03:21 UTC.

[Full CSV](data/new-nuget-packages-2026-12-28T03-21-11-206645Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-28 02:26:45 | [Agni.Postgres](https://www.nuget.org/packages/Agni.Postgres) | 2.0.0 | Agni contributors | PostgreSQL connections for Agni. |
| 2026-12-28 02:26:46 | [Agni.Sql](https://www.nuget.org/packages/Agni.Sql) | 2.0.0 | Agni contributors | Shared database types and command runtime for Agni. |
| 2026-12-28 02:26:46 | [Agni.SqlServer](https://www.nuget.org/packages/Agni.SqlServer) | 2.0.0 | Agni contributors | SQL Server connections for Agni. |
| 2026-12-28 02:26:47 | [Agni.Sqlite](https://www.nuget.org/packages/Agni.Sqlite) | 2.0.0 | Agni contributors | SQLite connections for Agni. |
| 2026-12-28 02:26:48 | [Agni.Redis](https://www.nuget.org/packages/Agni.Redis) | 2.0.0 | Agni contributors | Short-lived values in Redis for Agni. |
| 2026-12-28 02:44:01 | [CodeBrix.GraphicsCore.Android.ApacheLicenseForever](https://www.nuget.org/packages/CodeBrix.GraphicsCore.Android.ApacheLicenseForever) | 1.0.362.162 | Jeremy Ellis | The Android platform package of CodeBrix.GraphicsCore: runs CodeBrix.GraphicsCo… |
| 2026-12-28 02:54:00 | [OpenSafeAgentProtocol.Sdk](https://www.nuget.org/packages/OpenSafeAgentProtocol.Sdk) | 1.3.0 | Open Safe Agent Protocol Main… | Zero-dependency .NET SDK for the Open Safe Agent Protocol (OSAP). |
| 2026-12-28 02:57:30 | [TinComply](https://www.nuget.org/packages/TinComply) | 0.1.0 | TIN Comply | Official .NET client for the TIN Comply API: IRS TIN matching, EIN lookup, sanc… |
| 2026-12-28 03:04:12 | [Hmz.Core.Payments](https://www.nuget.org/packages/Hmz.Core.Payments) | 0.1.0 | Hmz | Provider-neutral stateless payment gateway and Vietnamese e-invoice primitives… |
| 2026-12-28 03:04:15 | [Hmz.Core.Payments.SePay](https://www.nuget.org/packages/Hmz.Core.Payments.SePay) | 0.1.0 | Hmz | Stateless SePay payment gateway, bank transfer webhook and IPN authenticator, V… |
| 2026-12-28 03:04:17 | [Hmz.Core.Payments.PayOS](https://www.nuget.org/packages/Hmz.Core.Payments.PayOS) | 0.1.0 | Hmz | Stateless PayOS v2 payment gateway adapter, canonical sorted-key HMAC-SHA256 re… |
| 2026-12-28 03:04:20 | [Hmz.Core.Payments.ViettelEInvoice](https://www.nuget.org/packages/Hmz.Core.Payments.ViettelEInvoice) | 0.1.0 | Hmz | Stateless Viettel S-Invoice v2 electronic invoice adapter with single-flight JW… |
| 2026-12-28 03:04:22 | [Hmz.Core.Payments.Testing](https://www.nuget.org/packages/Hmz.Core.Payments.Testing) | 0.1.0 | Hmz | Deterministic, resettable test doubles, DI replacement helpers, and standalone… |
| 2026-12-28 03:06:14 | [ZenValidation.Zendiator.PubSub](https://www.nuget.org/packages/ZenValidation.Zendiator.PubSub) | 0.2.0 | tkym | Validate messages once before publishing to Zendiator.PubSub topics. Supports k… |
| 2026-12-28 03:09:06 | [Identixia.FaceSdk](https://www.nuget.org/packages/Identixia.FaceSdk) | 2.0.1 | Identixia | Identixia FaceSDK for .NET MAUI: on-device face recognition, face detection, an… |
| 2026-12-28 03:09:08 | [Identixia.FaceSDK.Native](https://www.nuget.org/packages/Identixia.FaceSDK.Native) | 2.0.1 | Identixia | Identixia FaceSDK native server and desktop binding. |
| 2026-12-28 03:16:02 | [BrasilInterface](https://www.nuget.org/packages/BrasilInterface) | 1.0.0 | Pietro Bondioli | Brazilian documents, municipalities, holidays, amounts in words, Pix codes and… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
