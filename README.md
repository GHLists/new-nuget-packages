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

## Latest list — 2026-12-13 09:20 UTC

New packages created between 2026-12-13 08:21 UTC and 2026-12-13 09:20 UTC.

[Full CSV](data/new-nuget-packages-2026-12-13T09-20-06-072028Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-13 08:22:52 | [ZVec.NET](https://www.nuget.org/packages/ZVec.NET) | 1.0.0-rc1 | Ahmed Samir https://github.co… | High-performance .NET SDK for Alibaba ZVec — the "SQLite of Vector DBs". Zero-a… |
| 2026-12-13 08:30:00 | [SmoothEditor](https://www.nuget.org/packages/SmoothEditor) | 0.1.0 | hnanh90 | Block-based rich text editor for Blazor (server render modes, Tiptap core). Out… |
| 2026-12-13 09:08:28 | [Iyu.BulkImport.Excel](https://www.nuget.org/packages/Iyu.BulkImport.Excel) | 0.2.0 | iyulab | Spreadsheet input for Iyu.BulkImport - reads a sheet of an .xlsx or .xls workbo… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
