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

## Latest list — 2026-12-04 15:20 UTC

New packages created between 2026-12-04 14:20 UTC and 2026-12-04 15:20 UTC.

[Full CSV](data/new-nuget-packages-2026-12-04T15-20-41-01173Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-04 14:32:26 | [Multiverse.EntityFrameworkCore](https://www.nuget.org/packages/Multiverse.EntityFrameworkCore) | 2.1.50 | Muhammad Waseem | Entity Framework Core integration for Multiverse: store Country, Currency, Lang… |
| 2026-12-04 14:32:28 | [Multiverse.AspNetCore](https://www.nuget.org/packages/Multiverse.AspNetCore) | 2.1.50 | Muhammad Waseem | ASP.NET Core integration for Multiverse: DataAnnotations validation attributes… |
| 2026-12-04 14:32:50 | [Multiverse.FluentValidation](https://www.nuget.org/packages/Multiverse.FluentValidation) | 2.1.50 | Muhammad Waseem | FluentValidation rules for Multiverse: validate country, currency and language… |
| 2026-12-04 14:40:07 | [kajarlabs.Framework.NativeLibraries.Audio](https://www.nuget.org/packages/kajarlabs.Framework.NativeLibraries.Audio) | 0.1.0 | KAJAR LABS | Prebuilt native kl_audio shared libraries (miniaudio + stb_vorbis + opaque C99… |
| 2026-12-04 14:49:47 | [Suf2.Core](https://www.nuget.org/packages/Suf2.Core) | 0.1.1 | Ji Dong | Prototype authenticated SUF2 firmware packaging with address-preserving image i… |
| 2026-12-04 14:55:42 | [Novolis.Work.Abstractions](https://www.nuget.org/packages/Novolis.Work.Abstractions) | 2027.0.0.53 | Novolis | Provider-free work projects, issues, labels, templates, and store contracts. |
| 2026-12-04 14:55:44 | [Novolis.Work.Ledger](https://www.nuget.org/packages/Novolis.Work.Ledger) | 2027.0.0.53 | Novolis | File ledger adapter for Novolis.Work stores over Novolis.Workspaces.Ledger. |
| 2026-12-04 14:55:54 | [Novolis.Workspaces.Ledger](https://www.nuget.org/packages/Novolis.Workspaces.Ledger) | 2027.0.0.53 | Novolis | Generic work-item ledger over a whole multi-repo checkout: documents, active po… |
| 2026-12-04 14:55:56 | [Novolis.Workspaces.Ledger.DotNet](https://www.nuget.org/packages/Novolis.Workspaces.Ledger.DotNet) | 2027.0.0.53 | Novolis | Package-map dependency graph for work-item impact over a .NET multi-repo checko… |
| 2026-12-04 14:55:57 | [Novolis.Workspaces.Ledger.Git](https://www.nuget.org/packages/Novolis.Workspaces.Ledger.Git) | 2027.0.0.53 | Novolis | Git forest adapter for the work ledger: status matrix, base SHAs, and dirty foo… |
| 2026-12-04 15:00:48 | [AzDLQAnalyser](https://www.nuget.org/packages/AzDLQAnalyser) | 1.0.0 | DocktorDicking | Non-destructive CLI tool to inspect Azure Service Bus Topic Subscription Dead L… |
| 2026-12-04 15:01:28 | [Mma.Blazor](https://www.nuget.org/packages/Mma.Blazor) | 10.0.0 | MMA | Blazor/MVC localization components, FluentValidation integration, and Navigatio… |
| 2026-12-04 15:01:31 | [Mma.Caching](https://www.nuget.org/packages/Mma.Caching) | 10.0.0 | MMA | Unified ICacheService abstraction with MemoryCache and Redis implementations fo… |
| 2026-12-04 15:01:37 | [Mma.Core](https://www.nuget.org/packages/Mma.Core) | 10.0.0 | MMA | Shared domain entities, constants, enums, DTOs, and FluentValidation validators… |
| 2026-12-04 15:01:40 | [Mma.Email](https://www.nuget.org/packages/Mma.Email) | 10.0.0 | MMA | IEmailService abstraction with SMTP (FluentEmail) and Resend implementations fo… |
| 2026-12-04 15:01:44 | [Mma.EntityFramework](https://www.nuget.org/packages/Mma.EntityFramework) | 10.0.0 | MMA | Extensible EF Core DbContexts, entity configurations, audit/soft-delete interce… |
| 2026-12-04 15:01:48 | [Mma.Mapping.AutoMapper](https://www.nuget.org/packages/Mma.Mapping.AutoMapper) | 10.0.0 | MMA | AutoMapper implementation of IObjectMapper and pre-configured mapping profiles… |
| 2026-12-04 15:01:53 | [Mma.Mapping.Mapster](https://www.nuget.org/packages/Mma.Mapping.Mapster) | 10.0.0 | MMA | Mapster implementation of IObjectMapper and pre-configured IRegister mappings f… |
| 2026-12-04 15:02:00 | [Mma.Payments.Stripe](https://www.nuget.org/packages/Mma.Payments.Stripe) | 10.0.0 | MMA | Stripe payment service and models for MMA solutions. |
| 2026-12-04 15:02:07 | [Mma.Services](https://www.nuget.org/packages/Mma.Services) | 10.0.0 | MMA | Core application services (Identity, RBAC, Permissions, JWE Tokens, Notificatio… |
| 2026-12-04 15:02:11 | [Mma.Sms](https://www.nuget.org/packages/Mma.Sms) | 10.0.0 | MMA | ISmsService abstraction with SMS and WhatsApp sender implementations for MMA so… |
| 2026-12-04 15:02:17 | [Mma.Storage.Minio](https://www.nuget.org/packages/Mma.Storage.Minio) | 10.0.0 | MMA | MinIO object storage and attachment management services for MMA solutions. |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
