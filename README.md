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

## Latest list — 2026-12-28 11:19 UTC

New packages created between 2026-12-28 10:21 UTC and 2026-12-28 11:19 UTC.

[Full CSV](data/new-nuget-packages-2026-12-28T11-19-24-99622Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-28 10:21:12 | [Levante.Keyshift.EntityFrameworkCore](https://www.nuget.org/packages/Levante.Keyshift.EntityFrameworkCore) | 0.2.0 | Sergey Lapshin | Experimental. Encrypted properties in Entity Framework Core for Levante.Keyshif… |
| 2026-12-28 10:24:40 | [Shz.AspNetCore.BrowserSession](https://www.nuget.org/packages/Shz.AspNetCore.BrowserSession) | 0.5.0 | Shizaki | Package Description |
| 2026-12-28 10:25:48 | [EricksonLopez.Validation](https://www.nuget.org/packages/EricksonLopez.Validation) | 3.0.0 | Erickson Lopez | Vendor-neutral, zero-reflection validation contracts for EricksonLopez.* applic… |
| 2026-12-28 10:29:53 | [Arkki.Pdf.Invoicing](https://www.nuget.org/packages/Arkki.Pdf.Invoicing) | 1.4.0 | Arkki contributors | E-invoices for Arkki.Pdf: one invoice as Finvoice 3.0, Peppol BIS Billing 3.0,… |
| 2026-12-28 10:32:17 | [Vulthil.SharedKernel.Http](https://www.nuget.org/packages/Vulthil.SharedKernel.Http) | 2.3.0 | Vulthil | Turns the HTTP answers of a Vulthil.SharedKernel.Api service back into Result a… |
| 2026-12-28 10:32:18 | [Vulthil.SharedKernel.Infrastructure.SqlServer](https://www.nuget.org/packages/Vulthil.SharedKernel.Infrastructure.SqlServer) | 2.3.0 | Vulthil | Provider-specific EF Core mapping and optimizations for SQL Server and Azure SQ… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
