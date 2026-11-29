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

## Latest list — 2026-11-29 21:19 UTC

New packages created between 2026-11-29 20:21 UTC and 2026-11-29 21:19 UTC.

[Full CSV](data/new-nuget-packages-2026-11-29T21-19-28-978052Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-11-29 20:33:25 | [PayVouch.Storage.PostgreSql](https://www.nuget.org/packages/PayVouch.Storage.PostgreSql) | 0.1.1 | PayVouch | PayVouch PostgreSQL storage: operations, idempotency, ledger, webhook inbox. |
| 2026-11-29 20:33:28 | [PayVouch.Testing](https://www.nuget.org/packages/PayVouch.Testing) | 0.1.1 | PayVouch | PayVouch testing utilities: fake provider, terminal simulator, clocks, scenario… |
| 2026-11-29 20:33:30 | [PayVouch.Conformance](https://www.nuget.org/packages/PayVouch.Conformance) | 0.1.1 | PayVouch | Public conformance suite for third-party PayVouch provider adapters. Framework-… |
| 2026-11-29 20:33:31 | [PayVouch.Webhooks](https://www.nuget.org/packages/PayVouch.Webhooks) | 0.1.1 | PayVouch | PayVouch webhook handling: signature verification, inbox, outcome resolution. |
| 2026-11-29 20:33:35 | [PayVouch.Providers.Privy](https://www.nuget.org/packages/PayVouch.Providers.Privy) | 0.1.1 | PayVouch | Privy custody adapter: wallet signing, quorum authorization signatures, Svix we… |
| 2026-11-29 20:33:38 | [PayVouch.Core](https://www.nuget.org/packages/PayVouch.Core) | 0.1.1 | PayVouch | PayVouch core: money, intents, operations, idempotency, ledger, custody contrac… |
| 2026-11-29 20:33:41 | [PayVouch.AspNetCore](https://www.nuget.org/packages/PayVouch.AspNetCore) | 0.1.1 | PayVouch | PayVouch ASP.NET Core integration: charge/status/webhook endpoints, Privy webho… |
| 2026-11-29 20:33:42 | [PayVouch.Providers.Paystack](https://www.nuget.org/packages/PayVouch.Providers.Paystack) | 0.1.1 | PayVouch | Paystack provider adapter: checkout, verify, webhooks, and terminal (POS) clien… |
| 2026-11-29 20:33:45 | [PayVouch.Providers](https://www.nuget.org/packages/PayVouch.Providers) | 0.1.1 | PayVouch | PayVouch provider contracts: IProviderAdapter, profiles, retry/rate-limit polic… |
| 2026-11-29 20:34:40 | [PowerForge.Versioning](https://www.nuget.org/packages/PowerForge.Versioning) | 3.0.196 | Przemyslaw Klys | Discover and update versions declared in PowerForge project files. |
| 2026-11-29 20:36:40 | [PowerForge.Compiler](https://www.nuget.org/packages/PowerForge.Compiler) | 3.0.196 | Przemyslaw Klys | PowerShell compiler and artifact build services. |
| 2026-11-29 20:53:05 | [Hcoona.Nanopass](https://www.nuget.org/packages/Hcoona.Nanopass) | 0.1.0 | Shuai Zhang | Strongly typed Nanopass compiler framework for C# 15 and .NET 11 with increment… |
| 2026-11-29 20:59:12 | [AppLogger_Alekseev](https://www.nuget.org/packages/AppLogger_Alekseev) | 1.0.0 | Иванов Иван | Простой логгер для лабораторной работы |
| 2026-11-29 21:01:00 | [Togglemint](https://www.nuget.org/packages/Togglemint) | 0.0.1 | Togglemint | Reserved for the official Togglemint feature flag SDK. Not yet functional - see… |
| 2026-11-29 21:10:38 | [Aimock](https://www.nuget.org/packages/Aimock) | 0.1.0 | Yauhen Pyl | OpenAI-shaped mock endpoints for ASP.NET Core tests: fake answers, record real… |
| 2026-11-29 21:10:57 | [Xpandables.Handlers](https://www.nuget.org/packages/Xpandables.Handlers) | 11.0.0 | Francescolis | Mediator, request handlers and pipeline behaviors (pre, post, exception, author… |
| 2026-11-29 21:10:58 | [Xpandables.Sagas](https://www.nuget.org/packages/Xpandables.Sagas) | 11.0.0 | Francescolis | Distributed sagas over Xpandables.Events: orchestrated, observed and hybrid sag… |
| 2026-11-29 21:10:59 | [Xpandables.Generators](https://www.nuget.org/packages/Xpandables.Generators) | 11.0.0 | Francescolis | Roslyn source generators for the Xpandables libraries: AOT-safe handler registr… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
