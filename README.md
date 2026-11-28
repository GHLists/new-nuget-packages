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

## Latest list — 2026-11-28 14:21 UTC

New packages created between 2026-11-28 13:19 UTC and 2026-11-28 14:21 UTC.

[Full CSV](data/new-nuget-packages-2026-11-28T14-21-23-510759Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-11-28 13:22:39 | [Inertia.Net.Postgres](https://www.nuget.org/packages/Inertia.Net.Postgres) | 1.10.0 | Inertia.Net contributors | A PostgreSQL LISTEN/NOTIFY backplane for Inertia.Net live props: SSE and Signal… |
| 2026-11-28 13:26:15 | [Cemsamy.AspNetCore.ApiShieldPack](https://www.nuget.org/packages/Cemsamy.AspNetCore.ApiShieldPack) | 2.0.0 | Cem Samy | API hardening primitives for ASP.NET Core including CORS, compression, security… |
| 2026-11-28 13:26:17 | [Cemsamy.AspNetCore.JwtSecurityCore](https://www.nuget.org/packages/Cemsamy.AspNetCore.JwtSecurityCore) | 2.0.0 | Cem Samy | JWT authentication primitives and Argon2 password hashing for ASP.NET Core APIs. |
| 2026-11-28 13:26:18 | [Cemsamy.AspNetCore.RateLimitingPolicyPack](https://www.nuget.org/packages/Cemsamy.AspNetCore.RateLimitingPolicyPack) | 2.0.0 | Cem Samy | Named ASP.NET Core rate-limiting policies, subnet/user partitioning, and RFC 94… |
| 2026-11-28 13:26:20 | [Cemsamy.AspNetCore.ResilientHttpClientPack](https://www.nuget.org/packages/Cemsamy.AspNetCore.ResilientHttpClientPack) | 2.0.0 | Cem Samy | HTTP client resilience primitives for ASP.NET Core using the modern .NET resili… |
| 2026-11-28 13:26:22 | [Cemsamy.AspNetCore.TokenRevocationKit](https://www.nuget.org/packages/Cemsamy.AspNetCore.TokenRevocationKit) | 2.0.0 | Cem Samy | Distributed token revocation and blacklist services for ASP.NET Core JWT APIs w… |
| 2026-11-28 13:38:05 | [OneGTMLab.ShowRate](https://www.nuget.org/packages/OneGTMLab.ShowRate) | 1.0.0 | OneGTMLab | Meeting show-rate report for sales teams: from a CSV of booked meetings (status… |
| 2026-11-28 13:38:07 | [OneGTMLab.DiscountImpact](https://www.nuget.org/packages/OneGTMLab.DiscountImpact) | 1.0.0 | OneGTMLab | Discount impact calculator for SaaS and services sales: what a discount costs i… |
| 2026-11-28 13:38:37 | [Reeve.PluginAuthoring.TestKit](https://www.nuget.org/packages/Reeve.PluginAuthoring.TestKit) | 1.0.0 | grzonu | In-process test harness and recording fakes for Reeve plugins. Loads a plugin D… |
| 2026-11-28 13:52:33 | [ADT.DevDailyKit](https://www.nuget.org/packages/ADT.DevDailyKit) | 1.1.1 | Mazen Qasem | ASP.NET Core developer toolkit for .NET 8+ and .NET 10 providing DI access via… |
| 2026-11-28 13:58:44 | [Sze.Base.OtherQuote](https://www.nuget.org/packages/Sze.Base.OtherQuote) | 2.3.0 | Sze.Base.OtherQuote | Package Description |
| 2026-11-28 14:03:52 | [ISRPO_AppLogger_Lab5](https://www.nuget.org/packages/ISRPO_AppLogger_Lab5) | 1.0.0 | Splinter | Библиотека логирования. |
| 2026-11-28 14:06:00 | [PaymentProviders.Api.Core](https://www.nuget.org/packages/PaymentProviders.Api.Core) | 1.0.0 | Roman Lytvyn | Package Description |
| 2026-11-28 14:14:33 | [PaymentProviders.Api.SumUp](https://www.nuget.org/packages/PaymentProviders.Api.SumUp) | 1.0.0 | Roman Lytvyn | Package Description |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
