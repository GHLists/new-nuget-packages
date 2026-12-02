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

## Latest list — 2026-12-02 15:21 UTC

New packages created between 2026-12-02 14:21 UTC and 2026-12-02 15:21 UTC.

[Full CSV](data/new-nuget-packages-2026-12-02T15-21-10-249549Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-02 14:28:08 | [SoftwareFactory.Cli](https://www.nuget.org/packages/SoftwareFactory.Cli) | 0.1.0 | KickDevelops | The Software Factory command-line tool: guardrail hooks for Claude Code agents… |
| 2026-12-02 14:36:22 | [ImGui4NET.Template.MultiPlatforms](https://www.nuget.org/packages/ImGui4NET.Template.MultiPlatforms) | 1.93.1 | ImGui4NET contributors | .NET 10 app template for Dear ImGui with OpenGL, OpenGL ES, Vulkan, and optiona… |
| 2026-12-02 14:57:44 | [Ferrous.Analyzers](https://www.nuget.org/packages/Ferrous.Analyzers) | 3.4.0 | Brad Westness | Zero-runtime-dependency Roslyn analyzer & code-fix bundle for Ferrous (FE0001,… |
| 2026-12-02 15:00:44 | [Themia.ETax.Typst](https://www.nuget.org/packages/Themia.ETax.Typst) | 0.73.0 | Sarawut Phaekuntod | Prints Themia.ETax tax documents with the Typst modules tax/v2 (receipt / tax i… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
