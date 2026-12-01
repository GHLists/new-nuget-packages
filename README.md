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

## Latest list — 2026-12-01 16:19 UTC

New packages created between 2026-12-01 15:23 UTC and 2026-12-01 16:19 UTC.

[Full CSV](data/new-nuget-packages-2026-12-01T16-19-20-067919Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-01 15:27:07 | [E2e4.Office.Reflow](https://www.nuget.org/packages/E2e4.Office.Reflow) | 0.1.0 | E2e4 | Fills in the layout-dependent parts of Office documents through Microsoft Graph… |
| 2026-12-01 15:34:04 | [Gemli2Cypher](https://www.nuget.org/packages/Gemli2Cypher) | 1.0.0 | Gemli2Cypher | Gremlin-style graph API to Cypher string translator. No database connection req… |
| 2026-12-01 15:43:23 | [Peppers.GooglePlay.Requirements.Small](https://www.nuget.org/packages/Peppers.GooglePlay.Requirements.Small) | 1.0.0 | Jonathan Peppers | An Android library (Small) with fields that R8 can rename, optimize, and shrink… |
| 2026-12-01 15:43:43 | [Peppers.GooglePlay.Requirements.Medium](https://www.nuget.org/packages/Peppers.GooglePlay.Requirements.Medium) | 1.0.0 | Jonathan Peppers | An Android library (Medium) with fields that R8 can rename, optimize, and shrin… |
| 2026-12-01 15:44:04 | [Palate](https://www.nuget.org/packages/Palate) | 0.1.0 | TheCrystalize | Checks code and changes against the SPICE, SWEETS, and SALTY engineering princi… |
| 2026-12-01 15:44:13 | [Peppers.GooglePlay.Requirements.Large](https://www.nuget.org/packages/Peppers.GooglePlay.Requirements.Large) | 1.0.0 | Jonathan Peppers | An Android library (Large) with fields that R8 can rename, optimize, and shrink… |
| 2026-12-01 15:44:37 | [Palate.Analyzers](https://www.nuget.org/packages/Palate.Analyzers) | 0.1.0 | TheCrystalize | Roslyn analyzers for the SPICE, SWEETS, and SALTY engineering principles: the S… |
| 2026-12-01 15:44:55 | [Darp.CodeEditor.CSharpScript.Runner.Abstractions](https://www.nuget.org/packages/Darp.CodeEditor.CSharpScript.Runner.Abstractions) | 0.5.0 | rosslight GmbH | The interfaces that the runner side of a C# script API implements for Darp.Code… |
| 2026-12-01 15:51:23 | [Anarchy.Toolkit.Runtime.Workers.Caching](https://www.nuget.org/packages/Anarchy.Toolkit.Runtime.Workers.Caching) | 1.0.0 | Leandro Melão Medeiros | Snapshot refresher worker: loads registered snapshots on an interval, in parall… |
| 2026-12-01 15:51:27 | [Voltern.Starling](https://www.nuget.org/packages/Voltern.Starling) | 0.1.0 | Cody Mullins | Starling, an experimental web engine written in .NET. Load, drive and render pa… |
| 2026-12-01 15:57:31 | [Arcanic.Mediator.OpenTelemetry](https://www.nuget.org/packages/Arcanic.Mediator.OpenTelemetry) | 11.1.0 | Intello Solutions | OpenTelemetry integration for Arcanic.Mediator: call AddTelemetry() on the medi… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
