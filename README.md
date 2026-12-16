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

## Latest list — 2026-12-16 15:19 UTC

New packages created between 2026-12-16 14:22 UTC and 2026-12-16 15:19 UTC.

[Full CSV](data/new-nuget-packages-2026-12-16T15-19-36-703561Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-16 14:24:31 | [MoretusPDF](https://www.nuget.org/packages/MoretusPDF) | 0.1.0 | Atypical Consulting | Deterministic, fully managed PDF generation (QuestPDF-style fluent API) plus me… |
| 2026-12-16 14:33:17 | [Fuza.GameTools](https://www.nuget.org/packages/Fuza.GameTools) | 1.0.0 | Fuza | Game utilities for instructional use. |
| 2026-12-16 14:34:05 | [Santiago.GameTools](https://www.nuget.org/packages/Santiago.GameTools) | 1.0.1 | Santiago | Game utilities for instructional use. |
| 2026-12-16 15:02:56 | [Sunmeat.Scribe](https://www.nuget.org/packages/Sunmeat.Scribe) | 1.0.0 | Олександр Загоруйко | Your data. Beautiful documents. Generate PDF reports, Word documents, Excel spr… |
| 2026-12-16 15:06:33 | [Lokad.StTropez](https://www.nuget.org/packages/Lokad.StTropez) | 0.1.0 | Lokad | StTropez is a browser code editor with split views, change review and language… |
| 2026-12-16 15:09:21 | [TypeSafe.AI.Sdk.Microsoft.Extensions.AI](https://www.nuget.org/packages/TypeSafe.AI.Sdk.Microsoft.Extensions.AI) | 0.7.3 | Dario Kondratiuk | Experimental Microsoft.Extensions.AI IDecisionClient for the TypeSafe AI SDK. B… |
| 2026-12-16 15:09:45 | [DotCharm.Bubbles](https://www.nuget.org/packages/DotCharm.Bubbles) | 1.0.0 | Applied Inference Lab | A .NET 11 feature-for-feature port of Charmbracelet's Bubbles v2: reusable TUI… |
| 2026-12-16 15:12:35 | [Webority.Outbox.Testing](https://www.nuget.org/packages/Webority.Outbox.Testing) | 0.24.0 | Webority Technologies | Test doubles for Webority.Outbox: a recording queue handler with scripted outco… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
