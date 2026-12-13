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

## Latest list — 2026-12-13 01:18 UTC

New packages created between 2026-12-13 00:20 UTC and 2026-12-13 01:18 UTC.

[Full CSV](data/new-nuget-packages-2026-12-13T01-18-54-882071Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-13 00:29:13 | [AvroSharp.Idl](https://www.nuget.org/packages/AvroSharp.Idl) | 1.3.0 | zcsizmadia | Avro IDL (.avdl) for AvroSharp: protocols, schemas and imports, read as Apache… |
| 2026-12-13 00:29:14 | [AvroSharp.Migration](https://www.nuget.org/packages/AvroSharp.Migration) | 1.3.0 | zcsizmadia | Analyzers and code fixes that migrate code from Apache.Avro to AvroSharp: schem… |
| 2026-12-13 00:37:19 | [AIGuiders.Platform.Modeling.Presentation](https://www.nuget.org/packages/AIGuiders.Platform.Modeling.Presentation) | 0.2.6 | AI Guiders | Pure presentation domain — operators, tokens, screen composition algebra, logic… |
| 2026-12-13 00:49:52 | [Pons.Http](https://www.nuget.org/packages/Pons.Http) | 1.1.0 | novama | Small HTTP building blocks for Pons API clients: validated addresses and deadli… |
| 2026-12-13 00:57:43 | [Pons.Bazarr](https://www.nuget.org/packages/Pons.Bazarr) | 1.1.0 | novama | Read-only, resilient Bazarr API client with typed responses and source-generate… |
| 2026-12-13 00:57:55 | [Pons.Radarr](https://www.nuget.org/packages/Pons.Radarr) | 1.1.0 | novama | Read-only, resilient Radarr API client with typed responses and source-generate… |
| 2026-12-13 00:57:59 | [Pons.Sonarr](https://www.nuget.org/packages/Pons.Sonarr) | 1.1.0 | novama | Read-only, resilient Sonarr API client with typed responses and source-generate… |
| 2026-12-13 01:00:50 | [Pons.Tautulli](https://www.nuget.org/packages/Pons.Tautulli) | 1.1.0 | novama | Read-only, resilient Tautulli API client with typed responses and source-genera… |
| 2026-12-13 01:00:55 | [Pons.Seerr](https://www.nuget.org/packages/Pons.Seerr) | 1.1.0 | novama | Resilient Seerr API client with typed responses and source-generated JSON. |
| 2026-12-13 01:02:24 | [RxDBDotNet.SqlServer](https://www.nuget.org/packages/RxDBDotNet.SqlServer) | 2.0.0 | Ziptility,RxDBDotNet Contribu… | First-class SQL Server persistence provider for RxDBDotNet with RowVersion opti… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
