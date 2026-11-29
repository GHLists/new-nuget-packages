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

## Latest list — 2026-11-29 03:21 UTC

New packages created between 2026-11-29 02:19 UTC and 2026-11-29 03:21 UTC.

[Full CSV](data/new-nuget-packages-2026-11-29T03-21-37-359857Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-11-29 02:37:13 | [SimdImaging.Abstractions](https://www.nuget.org/packages/SimdImaging.Abstractions) | 0.1.0-alpha | Wall | Contracts for SimdImaging: the three working formats, pooled pixel buffers with… |
| 2026-11-29 02:37:19 | [SimdImaging.Processing](https://www.nuget.org/packages/SimdImaging.Processing) | 0.1.0-alpha | Wall | Pixel operators for SimdImaging: geometry (crop, pad, flip, rotate, resample),… |
| 2026-11-29 02:37:20 | [SimdImaging](https://www.nuget.org/packages/SimdImaging) | 0.1.0-alpha | Wall | Managed .NET image processing layer over Sdcb.SimdCodecs: load, save and the op… |
| 2026-11-29 02:42:27 | [Lemon.Templates.Desktop](https://www.nuget.org/packages/Lemon.Templates.Desktop) | 1.0.0 | Tracy Ma | Lightweight, Native AOT ready, cross-platform (Windows / macOS / Linux) Avaloni… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
