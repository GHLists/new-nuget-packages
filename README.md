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

## Latest list — 2026-12-10 11:20 UTC

New packages created between 2026-12-10 10:20 UTC and 2026-12-10 11:20 UTC.

[Full CSV](data/new-nuget-packages-2026-12-10T11-20-19-271363Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-10 10:38:09 | [PdfEngine.Net](https://www.nuget.org/packages/PdfEngine.Net) | 1.0.1 | Asmaa Mahmoud | HTML to PDF/A-3B engine written from scratch: own PDF writer, TrueType subsette… |
| 2026-12-10 10:38:46 | [CookieWatch](https://www.nuget.org/packages/CookieWatch) | 1.0.0 | Björnmamman AB | CookieWatch is cookie consent management for Umbraco 17, powered by vanilla-coo… |
| 2026-12-10 10:41:50 | [at.centauri.SmartDataCapture](https://www.nuget.org/packages/at.centauri.SmartDataCapture) | 1.0.0 | Centauri | Commercial barcode scanning SDK for .NET MAUI (Android and iOS): www.SmartDataC… |
| 2026-12-10 10:50:56 | [LowCodeHub.Identity](https://www.nuget.org/packages/LowCodeHub.Identity) | 0.1.0 | Ahmed Abuelnour | Gateway-signed internal identity tokens for ASP.NET Core microservices: the gat… |
| 2026-12-10 10:50:58 | [LowCodeHub.Identity.Server](https://www.nuget.org/packages/LowCodeHub.Identity.Server) | 0.1.0 | Ahmed Abuelnour | Ready-to-use identity for ASP.NET Core 11 built on ASP.NET Core Identity: regis… |
| 2026-12-10 10:51:00 | [LowCodeHub.Identity.Server.Dapper](https://www.nuget.org/packages/LowCodeHub.Identity.Server.Dapper) | 0.1.0 | Ahmed Abuelnour | Dapper storage for LowCodeHub.Identity.Server on SQL Server or PostgreSQL: ASP.… |
| 2026-12-10 10:51:02 | [LowCodeHub.Identity.Server.EntityFrameworkCore](https://www.nuget.org/packages/LowCodeHub.Identity.Server.EntityFrameworkCore) | 0.1.0 | Ahmed Abuelnour | Entity Framework Core storage for LowCodeHub.Identity.Server: ASP.NET Core Iden… |
| 2026-12-10 10:56:36 | [SharpTranslate](https://www.nuget.org/packages/SharpTranslate) | 0.1.0 | hhuck | Offline machine translation for .NET (no Python): OpenNMT/Marian (Opus-MT) and… |
| 2026-12-10 11:12:35 | [Coworkee.Widgets](https://www.nuget.org/packages/Coworkee.Widgets) | 0.1.45 | fgilde | Web components from Blazor for any page, also on other sites: custom elements w… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
