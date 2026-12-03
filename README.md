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

## Latest list — 2026-12-03 21:20 UTC

New packages created between 2026-12-03 20:19 UTC and 2026-12-03 21:20 UTC.

[Full CSV](data/new-nuget-packages-2026-12-03T21-20-43-096907Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-03 20:27:38 | [MWTech.Email](https://www.nuget.org/packages/MWTech.Email) | 0.1.0 | MWTech | Provider-independent .NET 10 email delivery with SMTP, SendGrid and Microsoft G… |
| 2026-12-03 20:27:42 | [Nexdevit.NexPdf](https://www.nuget.org/packages/Nexdevit.NexPdf) | 1.1.1 | Nexdevit.NexPdf | NexPDF for .NET: render, edit, convert, sign and validate PDF documents with th… |
| 2026-12-03 20:27:43 | [Nexdevit.NexPdf.Cloud](https://www.nuget.org/packages/Nexdevit.NexPdf.Cloud) | 1.1.1 | Nexdevit | Client for the NexPDF Cloud API: convert, OCR, merge, redact, encrypt and build… |
| 2026-12-03 20:33:40 | [PaymentProviders.Abstractions](https://www.nuget.org/packages/PaymentProviders.Abstractions) | 1.0.0 | Roman Lytvyn | Shared types and the general provider interface for .NET payment provider adapt… |
| 2026-12-03 20:36:43 | [SteamMcp](https://www.nuget.org/packages/SteamMcp) | 0.1.1 | SteamMcp | A read-only Model Context Protocol server for your Steam account. |
| 2026-12-03 20:46:25 | [GhaylStack.CLI](https://www.nuget.org/packages/GhaylStack.CLI) | 1.0.0 | GhaylStack | CLI tool for scaffolding and managing GhaylStack .NET projects. |
| 2026-12-03 20:58:45 | [Itselves.Analysers.Grpc](https://www.nuget.org/packages/Itselves.Analysers.Grpc) | 1.0.1 | maximiliysiss | Source generator that adds mockable Task/IAsyncEnumerable based interfaces to g… |
| 2026-12-03 21:01:16 | [Compze.DbPool.Service](https://www.nuget.org/packages/Compze.DbPool.Service) | 0.1.0-alpha | Lidbom Solutions AB | The DbPool service: one process on a trusted network that owns the PostgreSQL,… |
| 2026-12-03 21:01:23 | [Compze.DbPool.ServiceClient](https://www.nuget.org/packages/Compze.DbPool.ServiceClient) | 0.1.0-alpha | Lidbom Solutions AB | How the PostgreSQL, MySQL and SQL Server providers of Compze.DbPool reserve the… |
| 2026-12-03 21:04:34 | [Re.Module.Sdk](https://www.nuget.org/packages/Re.Module.Sdk) | 1.1.0 | Hoxiee | Stable module contract and conformance checks for Rook game modules. The module… |
| 2026-12-03 21:04:35 | [Re.Module.Contracts](https://www.nuget.org/packages/Re.Module.Contracts) | 1.1.0 | Hoxiee | The module compile surface: entry contract, conformance, product command ergono… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
