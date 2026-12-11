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

## Latest list — 2026-12-11 21:19 UTC

New packages created between 2026-12-11 20:20 UTC and 2026-12-11 21:19 UTC.

[Full CSV](data/new-nuget-packages-2026-12-11T21-19-35-521869Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-11 20:34:19 | [Saku.Hozon](https://www.nuget.org/packages/Saku.Hozon) | 1.0.0 | Saku | A save/load library for Godot 4 C# featuring source-generated serialization, ve… |
| 2026-12-11 20:40:38 | [CliffFormat](https://www.nuget.org/packages/CliffFormat) | 1.0.2 | CLIFF contributors | Official .NET implementation of CLIFF 1.0/1.1: data model, parser, serializer a… |
| 2026-12-11 20:40:40 | [CliffFormat.Cli](https://www.nuget.org/packages/CliffFormat.Cli) | 1.0.2 | CLIFF contributors | Command-line validator, RESX importer/exporter and catalog generator for CLIFF… |
| 2026-12-11 20:40:41 | [CliffFormat.Converters](https://www.nuget.org/packages/CliffFormat.Converters) | 1.0.2 | CLIFF contributors | RESX, JSON, YAML, CSV, PO, XLIFF, Fluent, Android and iOS resource converters f… |
| 2026-12-11 20:40:43 | [CliffFormat.Generators](https://www.nuget.org/packages/CliffFormat.Generators) | 1.0.2 | CLIFF contributors | Build-time C# and JSON catalog generation for CLIFF translation sets. |
| 2026-12-11 20:40:44 | [CliffFormat.MSBuild](https://www.nuget.org/packages/CliffFormat.MSBuild) | 1.0.2 | CLIFF contributors | MSBuild task that generates RESX files from CLIFF documents in Visual Studio an… |
| 2026-12-11 21:00:52 | [EFCore.SoftAudit.Core](https://www.nuget.org/packages/EFCore.SoftAudit.Core) | 1.3.0 | Maksym Chmel | Soft delete and audit fields for EF Core without an ASP.NET Core dependency: a… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
