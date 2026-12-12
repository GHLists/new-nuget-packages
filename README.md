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

## Latest list — 2026-12-12 13:20 UTC

New packages created between 2026-12-12 12:21 UTC and 2026-12-12 13:20 UTC.

[Full CSV](data/new-nuget-packages-2026-12-12T13-20-45-300768Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-12 12:22:55 | [Musictopia2.SimplePwaApp](https://www.nuget.org/packages/Musictopia2.SimplePwaApp) | 11.0.3 | musictopia | SimplePwaApp |
| 2026-12-12 12:26:31 | [Okito.CookieConsent.Umbraco](https://www.nuget.org/packages/Okito.CookieConsent.Umbraco) | 1.0.0 | Okito | Cookie consent banner for Umbraco with Google Consent Mode v2, IAB TCF v2.4 and… |
| 2026-12-12 12:31:54 | [ArturRios.Billing](https://www.nuget.org/packages/ArturRios.Billing) | 0.1.0 | Artur Rios | The provider-neutral billing contract: IBillingProvider, its neutral types and… |
| 2026-12-12 12:31:57 | [ArturRios.Billing.Gateway](https://www.nuget.org/packages/ArturRios.Billing.Gateway) | 0.1.0 | Artur Rios | The payment-gateway contract a billing engine uses to move money through a paym… |
| 2026-12-12 12:40:19 | [Savo](https://www.nuget.org/packages/Savo) | 1.0.2 | Savo contributors | A package manager for LLM skills: install, discover and load specialist skill p… |
| 2026-12-12 12:44:04 | [Distill.Mcp](https://www.nuget.org/packages/Distill.Mcp) | 0.2.0 | Derthert | MCP server for Distill: lets Claude, Copilot, Cursor and any other MCP client r… |
| 2026-12-12 13:11:09 | [ZoneTree.Sql.Client](https://www.nuget.org/packages/ZoneTree.Sql.Client) | 1.0.1 | Ahmed Yasin Koculu | The client of ZoneTree.Sql.Server: a native API shaped like ZoneTree.Sql's, and… |
| 2026-12-12 13:11:09 | [ZoneTree.Sql.Server](https://www.nuget.org/packages/ZoneTree.Sql.Server) | 1.0.1 | Ahmed Yasin Koculu | ZoneTree.Sql.Server serves ZoneTree.Sql databases to other processes over TCP a… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
