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

## Latest list — 2026-12-15 04:20 UTC

New packages created between 2026-12-15 03:22 UTC and 2026-12-15 04:20 UTC.

[Full CSV](data/new-nuget-packages-2026-12-15T04-20-14-214575Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-15 03:24:37 | [DP.Blazor.MapLibre.DirectionsPlugin](https://www.nuget.org/packages/DP.Blazor.MapLibre.DirectionsPlugin) | 2.1.3 | Denis Polagaev | Routing directions with interactive waypoints plugin for DP.Blazor.MapLibre. |
| 2026-12-15 03:24:40 | [DP.Blazor.MapLibre.NightLayerPlugin](https://www.nuget.org/packages/DP.Blazor.MapLibre.NightLayerPlugin) | 2.1.3 | Denis Polagaev | Day/night terminator overlay plugin for DP.Blazor.MapLibre. No external JavaScr… |
| 2026-12-15 03:24:41 | [DP.Blazor.MapLibre.InspectPlugin](https://www.nuget.org/packages/DP.Blazor.MapLibre.InspectPlugin) | 2.1.3 | Denis Polagaev | Vector source inspect control plugin for DP.Blazor.MapLibre. |
| 2026-12-15 04:04:23 | [TFM.Imaging](https://www.nuget.org/packages/TFM.Imaging) | 1.26.349.3 | Two Fat Monkeys | Pure managed image decoding for .NET: JPEG, PNG, GIF, TIFF and WebP, with EXIF.… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
