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

## Latest list — 2026-12-04 18:20 UTC

New packages created between 2026-12-04 17:23 UTC and 2026-12-04 18:20 UTC.

[Full CSV](data/new-nuget-packages-2026-12-04T18-20-40-190758Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-04 17:24:57 | [NHC.AspNetCore.Security](https://www.nuget.org/packages/NHC.AspNetCore.Security) | 1.0.0 | NHC Engineering | Reusable ASP.NET Core security middlewares and filters (endpoint allow-listing,… |
| 2026-12-04 17:25:03 | [NHC.Caching](https://www.nuget.org/packages/NHC.Caching) | 1.0.0 | NHC Engineering | Unified caching abstraction (ICacheService) with configurable Redis and In-Memo… |
| 2026-12-04 17:25:08 | [NHC.Configuration.Consul](https://www.nuget.org/packages/NHC.Configuration.Consul) | 1.0.0 | NHC Engineering | Consul key-value configuration client and DI registration configurable via the… |
| 2026-12-04 17:25:12 | [NHC.Documents.Excel](https://www.nuget.org/packages/NHC.Documents.Excel) | 1.0.0 | NHC Engineering | Generic NPOI-based Excel (.xlsx) export helper for strongly typed collections. |
| 2026-12-04 17:25:14 | [NHC.Documents.RazorViews](https://www.nuget.org/packages/NHC.Documents.RazorViews) | 1.0.0 | NHC Engineering | ASP.NET Core Razor view-to-HTML string rendering service (ITemplateService) con… |
| 2026-12-04 17:25:16 | [NHC.Events.InProcess](https://www.nuget.org/packages/NHC.Events.InProcess) | 1.0.0 | NHC Engineering | Lightweight DI-backed in-process event publisher and handler abstractions. |
| 2026-12-04 17:25:20 | [NHC.Http.RestClient](https://www.nuget.org/packages/NHC.Http.RestClient) | 1.0.0 | NHC Engineering | Configurable RestSharp HTTP client wrapper, safe proxy content-type sanitizatio… |
| 2026-12-04 17:25:24 | [NHC.Integrations.Core](https://www.nuget.org/packages/NHC.Integrations.Core) | 1.0.0 | NHC Engineering | Resilient Polly v8 HTTP proxy and IBM API Connect gateway infrastructure config… |
| 2026-12-04 17:25:29 | [NHC.Integrations.Notifications](https://www.nuget.org/packages/NHC.Integrations.Notifications) | 1.0.0 | NHC Engineering | Reusable IBM API Connect notification proxy clients (SMS, Email, OTP) built on… |
| 2026-12-04 17:25:33 | [NHC.Localization](https://www.nuget.org/packages/NHC.Localization) | 1.0.0 | NHC Engineering | JSON-backed IStringLocalizer and IStringLocalizerFactory configurable via the .… |
| 2026-12-04 17:25:36 | [NHC.RateLimiting](https://www.nuget.org/packages/NHC.RateLimiting) | 1.0.0 | NHC Engineering | Distributed rate limiting abstractions, Redis/cache store, ASP.NET Core action… |
| 2026-12-04 17:25:42 | [NHC.Security.Cryptography](https://www.nuget.org/packages/NHC.Security.Cryptography) | 1.0.0 | NHC Engineering | Symmetric string and binary/image AES encryption helpers configurable via the .… |
| 2026-12-04 17:25:48 | [NHC.Security.Jwe](https://www.nuget.org/packages/NHC.Security.Jwe) | 1.0.0 | NHC Engineering | JWE token validation service and ASP.NET Core authentication middleware configu… |
| 2026-12-04 17:25:53 | [NHC.Storage.S3](https://www.nuget.org/packages/NHC.Storage.S3) | 1.0.0 | NHC Engineering | S3-compatible object storage client and cached PKCS#12 certificate loader confi… |
| 2026-12-04 17:26:40 | [Bitwarden.Server.Sdk.Resources.Caching.Abstractions](https://www.nuget.org/packages/Bitwarden.Server.Sdk.Resources.Caching.Abstractions) | 0.1.0 | Bitwarden Inc. | How a Bitwarden service-owned cache entry is stored and keyed, shared by its ow… |
| 2026-12-04 17:27:32 | [Musictopia2.Scoresheets.ChinazoLibrary](https://www.nuget.org/packages/Musictopia2.Scoresheets.ChinazoLibrary) | 11.0.1 | Scoresheets.ChinazoLibrary | Package Description |
| 2026-12-04 17:28:08 | [Musictopia2.Scoresheets.CoreLibrary](https://www.nuget.org/packages/Musictopia2.Scoresheets.CoreLibrary) | 11.0.3 | Scoresheets.CoreLibrary | Package Description |
| 2026-12-04 17:28:39 | [Musictopia2.Scoresheets.CousinsLibrary](https://www.nuget.org/packages/Musictopia2.Scoresheets.CousinsLibrary) | 11.0.1 | Scoresheets.CousinsLibrary | Package Description |
| 2026-12-04 17:29:25 | [OPCFoundation.NetStandard.Opc.Ua.PackML.Client](https://www.nuget.org/packages/OPCFoundation.NetStandard.Opc.Ua.PackML.Client) | 2.0.3 | OPC Foundation | Typed client APIs for OPC 30050 PackML. |
| 2026-12-04 17:29:28 | [OPCFoundation.NetStandard.Opc.Ua.PackML.Server](https://www.nuget.org/packages/OPCFoundation.NetStandard.Opc.Ua.PackML.Server) | 2.0.3 | OPC Foundation | Provider-backed standalone and composable OPC 30050 PackML units. |
| 2026-12-04 17:38:25 | [OPCFoundation.NetStandard.Opc.Ua.Wot.Exporter](https://www.nuget.org/packages/OPCFoundation.NetStandard.Opc.Ua.Wot.Exporter) | 2.0.3 | OPC Foundation | Convert OPC UA NodeSet2 files to W3C WoT Thing Models. |
| 2026-12-04 17:40:57 | [Basic.Tiger](https://www.nuget.org/packages/Basic.Tiger) | 0.1.2 | jaredpar | Live Azure DevOps and Helix queries and actions for CI investigations. |
| 2026-12-04 17:43:09 | [Enrolamiento](https://www.nuget.org/packages/Enrolamiento) | 0.1.0 | Enrolamiento | SDK oficial de la API de Enrolamiento para .NET: certificaciones ante el SII, C… |
| 2026-12-04 18:06:01 | [KrapkaNet.EntityFramework.Migrations](https://www.nuget.org/packages/KrapkaNet.EntityFramework.Migrations) | 0.0.40-PR006-15 | Artem Dolya | Apply migrations and check schema readiness for a configured EF Core context. |
| 2026-12-04 18:06:02 | [KrapkaNet.Workers.Hosting](https://www.nuget.org/packages/KrapkaNet.Workers.Hosting) | 0.0.40-PR006-15 | Artem Dolya | Host background workers with a readiness check and a dependency injection scope… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
