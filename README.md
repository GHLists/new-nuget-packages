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

## Latest list — 2026-12-25 06:19 UTC

New packages created between 2026-12-25 05:22 UTC and 2026-12-25 06:19 UTC.

[Full CSV](data/new-nuget-packages-2026-12-25T06-19-24-045149Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-25 05:25:47 | [Superroute.STwin](https://www.nuget.org/packages/Superroute.STwin) | 0.1.0 | Superroute Inc. | sTwin for Windows: a warehouse or store floor plan as a detailed 3D scene, as a… |
| 2026-12-25 05:25:49 | [Superroute.STwin.Gtk](https://www.nuget.org/packages/Superroute.STwin.Gtk) | 0.1.0 | Superroute Inc. | sTwin for Linux: a warehouse or store floor plan as a detailed 3D scene, as a G… |
| 2026-12-25 05:27:41 | [CommitGenerator.DevToys](https://www.nuget.org/packages/CommitGenerator.DevToys) | 0.0.1 | gillian.godallier | DevToys extension (English / French): generates commit messages that follow Con… |
| 2026-12-25 05:53:06 | [MtlxWasmSharp](https://www.nuget.org/packages/MtlxWasmSharp) | 0.1.0 | MtlxWasmSharp contributors | Experimental generated typed C# bindings for MaterialX 1.39.5 compiled to WebAs… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
