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

## Latest list — 2026-11-29 00:20 UTC

New packages created between 2026-11-28 23:20 UTC and 2026-11-29 00:20 UTC.

[Full CSV](data/new-nuget-packages-2026-11-29T00-20-31-298234Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-11-28 23:45:34 | [StroykaDlyaNischety](https://www.nuget.org/packages/StroykaDlyaNischety) | 1.0.0 | StroykaDlyaNischety | Package Description |
| 2026-11-28 23:48:47 | [AltTextGeneratorAI.Optimizely](https://www.nuget.org/packages/AltTextGeneratorAI.Optimizely) | 1.0.0-beta1 | AltTextGeneratorAI | Writes SEO-friendly alt text for the images in your Optimizely CMS media librar… |
| 2026-11-28 23:51:47 | [Shojy.TypedIds](https://www.nuget.org/packages/Shojy.TypedIds) | 1.0.0 | TypedIds | Strongly typed IDs generated from an attribute. UUIDv7, UUIDv4, ULID and Nano I… |
| 2026-11-28 23:51:48 | [Shojy.TypedIds.EfCore](https://www.nuget.org/packages/Shojy.TypedIds.EfCore) | 1.0.0 | TypedIds.EfCore | EF Core value converters, key generation and registration for TypedIds. |
| 2026-11-28 23:52:47 | [Bitbound.LocalNotesMcp](https://www.nuget.org/packages/Bitbound.LocalNotesMcp) | 0.1.3 | Jared Goodwin | A Model Context Protocol (MCP) server for creating, reading, editing, and searc… |
| 2026-11-28 23:56:52 | [Custodian.AspNetCore](https://www.nuget.org/packages/Custodian.AspNetCore) | 1.0.0 | Custodian | Custodian for ASP.NET Core: processing-context middleware and rights, break-gla… |
| 2026-11-28 23:56:54 | [Custodian.Core](https://www.nuget.org/packages/Custodian.Core) | 1.0.0 | Custodian | Custodian core: personal-data model, processing context, policies, crypto, data… |
| 2026-11-28 23:56:56 | [Custodian.Dapper](https://www.nuget.org/packages/Custodian.Dapper) | 1.0.0 | Custodian | Custodian adapter for Dapper: connection decorator, type handlers, personal que… |
| 2026-11-28 23:56:57 | [Custodian.EntityFrameworkCore](https://www.nuget.org/packages/Custodian.EntityFrameworkCore) | 1.0.0 | Custodian | Custodian adapter for Entity Framework Core: conventions, interceptors, query f… |
| 2026-11-28 23:56:59 | [Custodian.KeyStores.Local](https://www.nuget.org/packages/Custodian.KeyStores.Local) | 1.0.0 | Custodian | Custodian local key store for development and tests. |
| 2026-11-28 23:57:01 | [Custodian.Onboarding](https://www.nuget.org/packages/Custodian.Onboarding) | 1.0.0 | Custodian | Custodian onboarding: scans a legacy database and proposes a GDPR classificatio… |
| 2026-11-28 23:57:02 | [Custodian.PostgreSql](https://www.nuget.org/packages/Custodian.PostgreSql) | 1.0.0 | Custodian | Custodian provider for PostgreSQL: transaction-local session context, row-level… |
| 2026-11-28 23:57:04 | [Custodian.SqlServer](https://www.nuget.org/packages/Custodian.SqlServer) | 1.0.0 | Custodian | Custodian provider for SQL Server: session context, row-level-security template… |
| 2026-11-28 23:57:08 | [Custodian.Tool](https://www.nuget.org/packages/Custodian.Tool) | 1.0.0 | Custodian | Custodian command-line tool: Art. 30 report, dry-run purge, audit verify, break… |
| 2026-11-29 00:10:43 | [OneGTMLab.WaterfallFillRate](https://www.nuget.org/packages/OneGTMLab.WaterfallFillRate) | 1.0.0 | OneGTMLab | Waterfall enrichment fill rate from a CSV of provider results: per provider fou… |
| 2026-11-29 00:10:45 | [OneGTMLab.TechnographicAdoption](https://www.nuget.org/packages/OneGTMLab.TechnographicAdoption) | 1.0.0 | OneGTMLab | Technographic adoption from a CSV of accounts and their technologies: accounts… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
