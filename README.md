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

## Latest list — 2026-12-20 02:19 UTC

New packages created between 2026-12-20 01:20 UTC and 2026-12-20 02:19 UTC.

[Full CSV](data/new-nuget-packages-2026-12-20T02-19-22-437735Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-20 01:58:00 | [Mofta7.Core](https://www.nuget.org/packages/Mofta7.Core) | 0.1.0 | Moaid Hathot | Provider-neutral token acquisition, account binding and optional caching for .N… |
| 2026-12-20 01:58:02 | [Mofta7.Entra](https://www.nuget.org/packages/Mofta7.Entra) | 0.1.0 | Moaid Hathot | Delegated Entra sign-in and protected token persistence for Mofta7, powered by… |
| 2026-12-20 01:58:03 | [Mofta7.OAuth](https://www.nuget.org/packages/Mofta7.OAuth) | 0.1.0 | Moaid Hathot | OAuth 2.0 client credentials provider for Mofta7, powered by Duende IdentityMod… |
| 2026-12-20 01:58:04 | [Mofta7.Http](https://www.nuget.org/packages/Mofta7.Http) | 0.1.0 | Moaid Hathot | Endpoint-bound HTTP bearer transport for Mofta7 token sources and scoped leases. |
| 2026-12-20 01:58:06 | [Mofta7.Policies](https://www.nuget.org/packages/Mofta7.Policies) | 0.1.0 | Moaid Hathot | Composable approval policies, lifetimes, scopes, reviews and revocable grants f… |
| 2026-12-20 01:58:07 | [Mofta7.Coordination](https://www.nuget.org/packages/Mofta7.Coordination) | 0.1.0 | Moaid Hathot | Coordinate explicit sign-ins, admission, audit and scoped execution leases with… |
| 2026-12-20 01:58:08 | [Mofta7.Inbox](https://www.nuget.org/packages/Mofta7.Inbox) | 0.1.0 | Moaid Hathot | Host-independent operator inbox for pending sign-ins and approvals, audit, noti… |
| 2026-12-20 01:58:10 | [Mofta7.Sqlite](https://www.nuget.org/packages/Mofta7.Sqlite) | 0.1.0 | Moaid Hathot | Single-owner SQLite approval store, opt-in automatic review settings and audit… |
| 2026-12-20 01:58:11 | [Mofta7.AspNetCore](https://www.nuget.org/packages/Mofta7.AspNetCore) | 0.1.0 | Moaid Hathot | Authenticated ASP.NET Core endpoints and an embeddable operator dashboard for t… |
| 2026-12-20 01:58:12 | [Mofta7.Mcp](https://www.nuget.org/packages/Mofta7.Mcp) | 0.1.0 | Moaid Hathot | Verified, exactly allowlisted Streamable HTTP tool access for agents with the o… |
| 2026-12-20 01:58:13 | [Mofta7](https://www.nuget.org/packages/Mofta7) | 0.1.0 | Moaid Hathot | Composable authentication for .NET agents. Fluent DI for Entra, OAuth, caching,… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
