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

## Latest list — 2026-12-26 04:22 UTC

New packages created between 2026-12-26 03:21 UTC and 2026-12-26 04:22 UTC.

[Full CSV](data/new-nuget-packages-2026-12-26T04-22-23-124065Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-26 03:29:10 | [DotNetCore.GrpcAdapter.TcpKestrel](https://www.nuget.org/packages/DotNetCore.GrpcAdapter.TcpKestrel) | 11.0.100 | Wallsmedia Ltd | Package Description |
| 2026-12-26 03:29:34 | [DotNetCore.AspNetCore.TcpKestrel](https://www.nuget.org/packages/DotNetCore.AspNetCore.TcpKestrel) | 11.0.100 | Wallsmedia Ltd | Package Description |
| 2026-12-26 03:34:05 | [Hmz.Core.Ledger](https://www.nuget.org/packages/Hmz.Core.Ledger) | 0.1.0 | Hmz | Immutable append-only double-entry journal, idempotent multi-bucket credit ledg… |
| 2026-12-26 03:34:08 | [Hmz.Core.Reporting](https://www.nuget.org/packages/Hmz.Core.Reporting) | 0.1.0 | Hmz | High-performance financial and operational reporting primitives for Hmz backend… |
| 2026-12-26 03:35:29 | [Laranet.DependencyInjection](https://www.nuget.org/packages/Laranet.DependencyInjection) | 0.4.11 | TheJavaZ | Optional convention-based service registration for Laranet applications, built… |
| 2026-12-26 03:35:31 | [Laranet.Permission](https://www.nuget.org/packages/Laranet.Permission) | 0.4.11 | TheJavaZ | Optional Identity-based roles and permissions with ASP.NET Core Authorization p… |
| 2026-12-26 03:37:32 | [OfficeDump](https://www.nuget.org/packages/OfficeDump) | 0.1.0 | office-format-testing contrib… | Dumps the structure of Office 97-2003 binary files (Word .doc, Excel .xls, Powe… |
| 2026-12-26 03:44:16 | [Argos.Client](https://www.nuget.org/packages/Argos.Client) | 0.4.2 | Lautaro Solis | Cliente de ARGOS para APIs ASP.NET Core: health checks en /health, captura y en… |
| 2026-12-26 03:56:12 | [KaasuFlow](https://www.nuget.org/packages/KaasuFlow) | 1.0.15 | KaasuFlow | 100% offline, private Liquid Glass personal money tracker PWA assets (single-fi… |
| 2026-12-26 03:57:15 | [CatSpeak.Storage](https://www.nuget.org/packages/CatSpeak.Storage) | 2.5.1 | Catspeak | Enterprise object storage library for Catspeak applications. Supports multi-buc… |
| 2026-12-26 03:57:17 | [CatSpeak.Notification](https://www.nuget.org/packages/CatSpeak.Notification) | 2.12.0 | Catspeak | Shared notification services for Catspeak applications. Supports Firestore in-a… |
| 2026-12-26 03:57:19 | [CatSpeak.AI](https://www.nuget.org/packages/CatSpeak.AI) | 1.1.0 | Catspeak | Thin, fail-closed .NET client for the CatSpeak AI Gateway covering Workload Pro… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
