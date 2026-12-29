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

## Latest list — 2026-12-29 17:23 UTC

New packages created between 2026-12-29 16:21 UTC and 2026-12-29 17:23 UTC.

[Full CSV](data/new-nuget-packages-2026-12-29T17-23-21-636029Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-29 16:39:22 | [EFCore.EntityHistory](https://www.nuget.org/packages/EFCore.EntityHistory) | 0.1.0 | Ilian Schokkaert | Records every change to the entities an application wants logged: who changed w… |
| 2026-12-29 17:03:20 | [wcom-getitup.win-x64](https://www.nuget.org/packages/wcom-getitup.win-x64) | 2026.12.29.13 | GetIt | Windows development-environment installer orchestrator: interactive multi-selec… |
| 2026-12-29 17:03:27 | [wcom-getitup.win-arm64](https://www.nuget.org/packages/wcom-getitup.win-arm64) | 2026.12.29.13 | GetIt | Windows development-environment installer orchestrator: interactive multi-selec… |
| 2026-12-29 17:09:45 | [EBay.OtherApis](https://www.nuget.org/packages/EBay.OtherApis) | 0.6.1 | eBay | Other APIs SDK for eBay |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
