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

## Latest list — 2026-12-02 23:21 UTC

New packages created between 2026-12-02 22:19 UTC and 2026-12-02 23:21 UTC.

[Full CSV](data/new-nuget-packages-2026-12-02T23-21-43-298641Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-02 22:32:21 | [DepRisk.Cli](https://www.nuget.org/packages/DepRisk.Cli) | 1.0.0 | Jahed Kabiri | Reachability-aware, uncertainty-driven dependency vulnerability triage and veri… |
| 2026-12-02 22:40:28 | [NuGetFunctionalTest_771df0a0943c42efba6c3f47c47c92ed](https://www.nuget.org/packages/NuGetFunctionalTest_771df0a0943c42efba6c3f47c47c92ed) | 1.0.0-v639318480250… | cloudtest | This is a test package created by the NuGet team. |
| 2026-12-02 22:41:29 | [ClientVersionTooLow9627b9f008754d40b90b19c25f75d989](https://www.nuget.org/packages/ClientVersionTooLow9627b9f008754d40b90b19c25f75d989) | 1.0.0 | cloudtest | This is a test package created by the NuGet team. |
| 2026-12-02 22:41:31 | [ClientVersionTooLow6835ad4f3fcc4007b4b44e169760198e](https://www.nuget.org/packages/ClientVersionTooLow6835ad4f3fcc4007b4b44e169760198e) | 1.0.0 | cloudtest | This is a test package created by the NuGet team. |
| 2026-12-02 22:41:36 | [GetUpdates1199RegressionTest.0e5e6d082a7e4e829d09d933ca8753a4](https://www.nuget.org/packages/GetUpdates1199RegressionTest.0e5e6d082a7e4e829d09d933ca8753a4) | 6393181.480927.4088… | cloudtest | This is a test package created by the NuGet team. |
| 2026-12-02 22:42:59 | [NuGetFunctionalTest_419b15c6d963417b8c4e570d1d75558f](https://www.nuget.org/packages/NuGetFunctionalTest_419b15c6d963417b8c4e570d1d75558f) | 1.0.0-v639318481758… | cloudtest | This is a test package created by the NuGet team. |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
