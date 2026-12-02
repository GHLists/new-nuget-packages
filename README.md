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

## Latest list — 2026-12-02 22:19 UTC

New packages created between 2026-12-02 21:21 UTC and 2026-12-02 22:19 UTC.

[Full CSV](data/new-nuget-packages-2026-12-02T22-19-38-440153Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-02 21:33:31 | [RecursiveAI.OneApp](https://www.nuget.org/packages/RecursiveAI.OneApp) | 1.0.0 | Recursive AI, LLC | Desktop app framework for .NET with an HTML and CSS UI: markup components or HT… |
| 2026-12-02 21:33:32 | [RecursiveAI.OneApp.Browser](https://www.nuget.org/packages/RecursiveAI.OneApp.Browser) | 1.0.0 | Recursive AI, LLC | Runs OneUI components in the browser on browser-wasm: each top-level component… |
| 2026-12-02 21:33:35 | [RecursiveAI.OneApp.Kit](https://www.nuget.org/packages/RecursiveAI.OneApp.Kit) | 1.0.0 | Recursive AI, LLC | The default component kit for OneApp: buttons, inputs, checkboxes, switches, ca… |
| 2026-12-02 21:33:47 | [RecursiveAI.OneApp.Cli](https://www.nuget.org/packages/RecursiveAI.OneApp.Cli) | 1.0.0 | Recursive AI, LLC | The oneapp command line tool: runs a OneApp app with its development listener o… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
