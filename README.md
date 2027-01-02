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

## Latest list — 2027-01-02 16:19 UTC

New packages created between 2027-01-02 15:23 UTC and 2027-01-02 16:19 UTC.

[Full CSV](data/new-nuget-packages-2027-01-02T16-19-50-829679Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2027-01-02 15:38:00 | [FluentCMS.Plugins.ContentTypes.Admin](https://www.nuget.org/packages/FluentCMS.Plugins.ContentTypes.Admin) | 1.5.0 | FluentCMS | The admin half of the FluentCMS content types plugin: the types a user defines… |
| 2027-01-02 15:38:05 | [FluentCMS.Plugins.ContentTypes](https://www.nuget.org/packages/FluentCMS.Plugins.ContentTypes) | 1.5.0 | FluentCMS | Content types for FluentCMS that are defined while the host runs: endpoints to… |
| 2027-01-02 15:41:25 | [DualWriteMapper.XrmToolBox](https://www.nuget.org/packages/DualWriteMapper.XrmToolBox) | 1.0.0 | Mostafa Ali | Read-only. Builds dual-write ValueMaps from F&O enums and Dataverse choices, co… |
| 2027-01-02 15:46:50 | [AntHelper.Authentication](https://www.nuget.org/packages/AntHelper.Authentication) | 1.0.128 | Antbuild | The one way an Ant gateway or API checks an access token of the Ant identity se… |
| 2027-01-02 15:46:50 | [AntHelper.FinanceSync](https://www.nuget.org/packages/AntHelper.FinanceSync) | 1.0.128 | Antbuild | The neutral contract for sending a posted finance document to an outside financ… |
| 2027-01-02 15:57:20 | [MyJetWallet.Service.AntiAbuse.Client](https://www.nuget.org/packages/MyJetWallet.Service.AntiAbuse.Client) | 2.4.0 | MyJetWallet | Package Description |
| 2027-01-02 16:00:24 | [ReactiveUI.Uno.Unsafe](https://www.nuget.org/packages/ReactiveUI.Uno.Unsafe) | 27.1.0 | ReactiveUI and Contributors | Reflection-based ReactiveUI.Uno APIs that are not safe to trim or to compile ah… |
| 2027-01-02 16:00:25 | [ReactiveUI.Uno.Unsafe.Reactive](https://www.nuget.org/packages/ReactiveUI.Uno.Unsafe.Reactive) | 27.1.0 | ReactiveUI and Contributors | Reflection-based ReactiveUI.Uno.Reactive APIs that are not safe to trim or to c… |
| 2027-01-02 16:02:09 | [Loscardos.ShopeeSdk.Abstractions](https://www.nuget.org/packages/Loscardos.ShopeeSdk.Abstractions) | 1.0.0 | Loscardos | Public abstractions, configuration, token contracts, manager interfaces, and we… |
| 2027-01-02 16:02:10 | [Loscardos.ShopeeSdk.Core](https://www.nuget.org/packages/Loscardos.ShopeeSdk.Core) | 1.0.0 | Loscardos | Core Shopee Open API signing, HTTP client, auth, token refresh, rate limiting,… |
| 2027-01-02 16:02:10 | [Loscardos.ShopeeSdk.Extensions.DependencyInjection](https://www.nuget.org/packages/Loscardos.ShopeeSdk.Extensions.DependencyInjection) | 1.0.0 | Loscardos | ASP.NET Core dependency injection registration for the Loscardos Shopee SDK. |
| 2027-01-02 16:02:11 | [Loscardos.ShopeeSdk.Generated](https://www.nuget.org/packages/Loscardos.ShopeeSdk.Generated) | 1.0.0 | Loscardos | Generated DTO contracts for the Loscardos Shopee Open API SDK. |
| 2027-01-02 16:02:12 | [Loscardos.ShopeeSdk.Storage.EntityFramework](https://www.nuget.org/packages/Loscardos.ShopeeSdk.Storage.EntityFramework) | 1.0.0 | Loscardos | Entity Framework Core token storage and ASP.NET Data Protection token encryptio… |
| 2027-01-02 16:02:35 | [Loscardos.TikTokPartnerSdk.Extensions.DependencyInjection](https://www.nuget.org/packages/Loscardos.TikTokPartnerSdk.Extensions.DependencyInjection) | 1.0.0 | Loscardos | ASP.NET Core dependency injection helpers for TikTok Partner SDK. |
| 2027-01-02 16:02:35 | [Loscardos.TikTokPartnerSdk.Abstractions](https://www.nuget.org/packages/Loscardos.TikTokPartnerSdk.Abstractions) | 1.0.0 | Loscardos | Core abstractions for the TikTok Partner SDK runtime, auth, and generated APIs. |
| 2027-01-02 16:02:35 | [Loscardos.TikTokPartnerSdk.Storage.EntityFramework](https://www.nuget.org/packages/Loscardos.TikTokPartnerSdk.Storage.EntityFramework) | 1.0.0 | Loscardos | Entity Framework Core token storage and token protection for TikTok Partner SDK. |
| 2027-01-02 16:02:36 | [Loscardos.TikTokPartnerSdk.Core](https://www.nuget.org/packages/Loscardos.TikTokPartnerSdk.Core) | 1.0.0 | Loscardos | Runtime HTTP, auth, token, and generated manager implementations for TikTok Par… |
| 2027-01-02 16:02:37 | [Loscardos.TikTokPartnerSdk.Generated](https://www.nuget.org/packages/Loscardos.TikTokPartnerSdk.Generated) | 1.0.0 | Loscardos | Committed generated DTO contracts for the TikTok Partner SDK. |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
