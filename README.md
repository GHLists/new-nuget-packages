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

## Latest list — 2026-11-29 18:22 UTC

New packages created between 2026-11-29 17:20 UTC and 2026-11-29 18:22 UTC.

[Full CSV](data/new-nuget-packages-2026-11-29T18-22-02-366764Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-11-29 17:30:11 | [MattEland.HopeLab.Avalonia.Docs](https://www.nuget.org/packages/MattEland.HopeLab.Avalonia.Docs) | 0.2.42 | Matt Eland | A repo's Markdown docs as a browsable, themed reader for the HopeLab Avalonia a… |
| 2026-11-29 17:33:04 | [Fuaran.UI.Renderer.Feliz](https://www.nuget.org/packages/Fuaran.UI.Renderer.Feliz) | 0.110.0 | Andrew J. Willshire | Feliz interop for the Fuaran client renderer: converts the renderer's opaque Re… |
| 2026-11-29 17:46:45 | [Sunmeat.Guard](https://www.nuget.org/packages/Sunmeat.Guard) | 1.0.0 | Олександр Загоруйко | Validate everything. Complicate nothing. Guard clauses, boolean checks, fluent… |
| 2026-11-29 17:56:52 | [Docket](https://www.nuget.org/packages/Docket) | 0.6.0 | docket | Stable document and decision IDs for markdown docs, with a reference linter and… |
| 2026-11-29 18:13:23 | [reubwa.Markd](https://www.nuget.org/packages/reubwa.Markd) | 1.0.0 | Reuben Waring | Simple Markdown outputting library |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
