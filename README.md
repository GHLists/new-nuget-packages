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

## Latest list — 2026-12-05 08:18 UTC

New packages created between 2026-12-05 07:19 UTC and 2026-12-05 08:18 UTC.

[Full CSV](data/new-nuget-packages-2026-12-05T08-18-55-941304Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-05 07:29:39 | [Gua.Execution](https://www.nuget.org/packages/Gua.Execution) | 0.1.1 | Gua contributors | Gua QA foundation: Gua.Execution. |
| 2026-12-05 07:34:03 | [Gua.Cloud.Client](https://www.nuget.org/packages/Gua.Cloud.Client) | 0.1.1 | Gua contributors | Gua QA foundation: Gua.Cloud.Client. |
| 2026-12-05 07:39:18 | [Gua.Execution.Godot](https://www.nuget.org/packages/Gua.Execution.Godot) | 0.1.1 | Gua contributors | Gua QA foundation: Gua.Execution.Godot. |
| 2026-12-05 07:45:02 | [Gua.Execution.Unity](https://www.nuget.org/packages/Gua.Execution.Unity) | 0.1.1 | Gua contributors | Gua QA foundation: Gua.Execution.Unity. |
| 2026-12-05 07:49:07 | [Gua.Execution.Custom](https://www.nuget.org/packages/Gua.Execution.Custom) | 0.1.1 | Gua contributors | Gua QA foundation: Gua.Execution.Custom. |
| 2026-12-05 07:52:46 | [Conch.any](https://www.nuget.org/packages/Conch.any) | 0.6.0 | Tom Laird-McConnell | A TUI application shell: a windowing environment for terminal apps. Hosts multi… |
| 2026-12-05 07:54:20 | [Gua.Execution.Cloud](https://www.nuget.org/packages/Gua.Execution.Cloud) | 0.1.1 | Gua contributors | Gua QA foundation: Gua.Execution.Cloud. |
| 2026-12-05 07:55:29 | [Conch.linux-arm64](https://www.nuget.org/packages/Conch.linux-arm64) | 0.6.0 | Tom Laird-McConnell | A TUI application shell: a windowing environment for terminal apps. Hosts multi… |
| 2026-12-05 07:58:12 | [Conch.linux-x64](https://www.nuget.org/packages/Conch.linux-x64) | 0.6.0 | Tom Laird-McConnell | A TUI application shell: a windowing environment for terminal apps. Hosts multi… |
| 2026-12-05 07:59:05 | [Gua.QA.Runner](https://www.nuget.org/packages/Gua.QA.Runner) | 0.1.1 | Gua contributors | Gua QA foundation: Gua.QA.Runner. |
| 2026-12-05 08:00:44 | [Conch.osx-arm64](https://www.nuget.org/packages/Conch.osx-arm64) | 0.6.0 | Tom Laird-McConnell | A TUI application shell: a windowing environment for terminal apps. Hosts multi… |
| 2026-12-05 08:02:56 | [Conch.win-arm64](https://www.nuget.org/packages/Conch.win-arm64) | 0.6.0 | Tom Laird-McConnell | A TUI application shell: a windowing environment for terminal apps. Hosts multi… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
