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

## Latest list — 2026-12-13 22:21 UTC

New packages created between 2026-12-13 21:21 UTC and 2026-12-13 22:21 UTC.

[Full CSV](data/new-nuget-packages-2026-12-13T22-21-40-161889Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-13 21:29:29 | [TextEmbeddings.NET](https://www.nuget.org/packages/TextEmbeddings.NET) | 0.2.1 | Lance Wright | CPU-friendly ONNX text embeddings and lightweight semantic search for .NET. |
| 2026-12-13 21:29:30 | [TextEmbeddings.NET.PgVector](https://www.nuget.org/packages/TextEmbeddings.NET.PgVector) | 0.2.1 | Lance Wright | PostgreSQL/pgvector native candidate search and conversion helpers for TextEmbe… |
| 2026-12-13 21:29:33 | [TextEmbeddings.NET.SqlServer](https://www.nuget.org/packages/TextEmbeddings.NET.SqlServer) | 0.2.1 | Lance Wright | SQL Server 2025 and Azure SQL native vector semantic candidate search for TextE… |
| 2026-12-13 21:29:33 | [MeddlingIdiot.Velopack.Avalonia](https://www.nuget.org/packages/MeddlingIdiot.Velopack.Avalonia) | 1.2.4 | MeddlingIdiot | An Avalonia window showing a Velopack update downloading and installing, driven… |
| 2026-12-13 21:29:34 | [MeddlingIdiot.Velopack.Wpf](https://www.nuget.org/packages/MeddlingIdiot.Velopack.Wpf) | 1.2.4 | MeddlingIdiot | A WPF window showing a Velopack update downloading and installing, driven by Me… |
| 2026-12-13 21:30:41 | [Arkanis.EntityFrameworkCore.SchemaReleases](https://www.nuget.org/packages/Arkanis.EntityFrameworkCore.SchemaReleases) | 1.0.0 | FatalMerlin, TheKronnY and co… | Zero-downtime EF Core migrations on PostgreSQL: classifies migrations as expand… |
| 2026-12-13 21:37:03 | [AintScenarioPracticeEngine](https://www.nuget.org/packages/AintScenarioPracticeEngine) | 0.1.0 | AintScenarioPracticeEngine | AINT Conversation Practice Toolkit - general wellbeing conversation practice pr… |
| 2026-12-13 22:01:59 | [StrictTime](https://www.nuget.org/packages/StrictTime) | 0.1.0 | Nour Ibrahim | Explicit temporal types and validation policies for .NET. |
| 2026-12-13 22:04:29 | [MasonLab.PostgresSearch](https://www.nuget.org/packages/MasonLab.PostgresSearch) | 0.1.0 | MasonLab | Search box and command-palette search for EF Core on PostgreSQL that works for… |
| 2026-12-13 22:08:02 | [StowDB.Client](https://www.nuget.org/packages/StowDB.Client) | 2.0.0-rc1 | System D AB | The .NET client for StowDB, the correct, concise document database for .NET: ty… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
