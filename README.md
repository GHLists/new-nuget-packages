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

## Latest list — 2026-12-02 05:19 UTC

New packages created between 2026-12-02 04:20 UTC and 2026-12-02 05:19 UTC.

[Full CSV](data/new-nuget-packages-2026-12-02T05-19-44-59914Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-02 04:54:04 | [Jarvis.PluginLibrary](https://www.nuget.org/packages/Jarvis.PluginLibrary) | 1.0.0 | PluginLibrary | SDK para criar plugins do J.A.R.V.I.S (IJarvisCommand). SdkVersion 1. |
| 2026-12-02 05:05:10 | [Garden.Bluetooth](https://www.nuget.org/packages/Garden.Bluetooth) | 10.1.0 | John Doe | Package Description |
| 2026-12-02 05:07:32 | [Hypapdf](https://www.nuget.org/packages/Hypapdf) | 0.1.0 | Hypapdf contributors | Fast, dependency-free PDF reader for .NET: document structure, metadata, stream… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
