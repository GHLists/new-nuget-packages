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

## Latest list — 2026-12-20 07:20 UTC

New packages created between 2026-12-20 06:19 UTC and 2026-12-20 07:20 UTC.

[Full CSV](data/new-nuget-packages-2026-12-20T07-20-51-561048Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-20 06:30:56 | [QuickLook.Exiv2](https://www.nuget.org/packages/QuickLook.Exiv2) | 1.0.0 | Exiv2 authors and QL-Win cont… | Native Exiv2 for Windows x64 with QuickLook exports for EXIF metadata, orientat… |
| 2026-12-20 06:40:29 | [Chordly](https://www.nuget.org/packages/Chordly) | 0.1.0 | Kinetic Software | An MCP server for Discord: read and send messages, manage channels, roles and m… |
| 2026-12-20 06:50:38 | [SipeSistemas.Fiscal.Postgres](https://www.nuget.org/packages/SipeSistemas.Fiscal.Postgres) | 1.16.0 | Sipe Sistemas | Numeração de documentos fiscais (NF-e, NFC-e e NFS-e) persistida no PostgreSQL:… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
