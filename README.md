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

## Latest list — 2026-12-12 23:20 UTC

New packages created between 2026-12-12 22:20 UTC and 2026-12-12 23:20 UTC.

[Full CSV](data/new-nuget-packages-2026-12-12T23-20-59-062883Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-12 22:29:07 | [Ferrum.Excel](https://www.nuget.org/packages/Ferrum.Excel) | 0.1.0 | Patrick Kearns | High-performance column-selective .xlsx / Excel reader for .NET. Faster than th… |
| 2026-12-12 22:30:58 | [MasonLab.Fbr.DigitalInvoicing](https://www.nuget.org/packages/MasonLab.Fbr.DigitalInvoicing) | 0.1.0-preview | MasonLab | Unofficial open-source client for Pakistan FBR Digital Invoicing (DI) API. Not… |
| 2026-12-12 22:30:59 | [MasonLab.Fbr.DigitalInvoicing.Qr](https://www.nuget.org/packages/MasonLab.Fbr.DigitalInvoicing.Qr) | 0.1.0-preview | MasonLab | Dependency-free QR code (version 2, 25x25) for FBR Digital Invoicing invoice nu… |
| 2026-12-12 22:30:59 | [MasonLab.Fbr.DigitalInvoicing.Testing](https://www.nuget.org/packages/MasonLab.Fbr.DigitalInvoicing.Testing) | 0.1.0-preview | MasonLab | In-process fake FBR Digital Invoicing server for development and tests, with a… |
| 2026-12-12 22:39:27 | [Sigixo.Client](https://www.nuget.org/packages/Sigixo.Client) | 0.1.0 | Sigixo | Cliente .NET de la API pública de Sigixo: documentos, render, trabajos, plantil… |
| 2026-12-12 22:50:56 | [UnicodeKruti](https://www.nuget.org/packages/UnicodeKruti) | 0.1.0 | Jawwad Ahmad | Convert Hindi text between Unicode and KrutiDev 010. Free online converter at u… |
| 2026-12-12 22:52:22 | [JayCo413.DataManager.Base](https://www.nuget.org/packages/JayCo413.DataManager.Base) | 2.1.2 | Slade Digital, LLC | Provider-agnostic building blocks for data access, database migrations, environ… |
| 2026-12-12 22:52:23 | [JayCo413.DataManager.Excel](https://www.nuget.org/packages/JayCo413.DataManager.Excel) | 2.1.2 | Slade Digital, LLC | Excel workbook import, query, export, and update support for DataManager consum… |
| 2026-12-12 22:52:24 | [JayCo413.DataManager.PostgreSql](https://www.nuget.org/packages/JayCo413.DataManager.PostgreSql) | 2.1.2 | Slade Digital, LLC | PostgreSQL (Npgsql) provider implementation for DataManager base database abstr… |
| 2026-12-12 22:52:25 | [JayCo413.DataManager.Sqlite](https://www.nuget.org/packages/JayCo413.DataManager.Sqlite) | 2.1.2 | Slade Digital, LLC | SQLite provider implementation for DataManager base database abstractions. |
| 2026-12-12 22:52:26 | [JayCo413.DataManager.SqlServer](https://www.nuget.org/packages/JayCo413.DataManager.SqlServer) | 2.1.2 | Slade Digital, LLC | SQL Server provider implementation for DataManager base database abstractions. |
| 2026-12-12 22:52:37 | [JayCo413.AvaloniaMdi](https://www.nuget.org/packages/JayCo413.AvaloniaMdi) | 1.0.0 | Slade Digital, LLC | Multiple-document interface (window-in-window) for Avalonia: a desktop surface… |
| 2026-12-12 22:54:05 | [AIGuiders.Platform.Modeling.Cockpit.Las](https://www.nuget.org/packages/AIGuiders.Platform.Modeling.Cockpit.Las) | 0.2.2 | AI Guiders | Lamp Annunciator System (LAS) — W/C/A Korry cell shapes, Dark Cockpit filtering… |
| 2026-12-12 22:55:12 | [Dotbound](https://www.nuget.org/packages/Dotbound) | 0.1.0 | David Retzlaff | MCP server and CLI for DDD and Clean Architecture analysis of C# solutions. |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
