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

## Latest list — 2026-12-27 10:20 UTC

New packages created between 2026-12-27 09:20 UTC and 2026-12-27 10:20 UTC.

[Full CSV](data/new-nuget-packages-2026-12-27T10-20-13-866658Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-27 09:23:19 | [Gufel.QrRender.Inkscape](https://www.nuget.org/packages/Gufel.QrRender.Inkscape) | 2.1.1 | mahdiit | Optional Inkscape CLI SVG to PNG and PDF exporter for Gufel.QrRender. |
| 2026-12-27 09:23:20 | [Gufel.QrRender.MagickNet](https://www.nuget.org/packages/Gufel.QrRender.MagickNet) | 2.1.1 | mahdiit | Optional Magick.NET SVG to PNG and PDF exporter and raster logo loader for Gufe… |
| 2026-12-27 09:23:22 | [Gufel.QrRender.SkiaSharp](https://www.nuget.org/packages/Gufel.QrRender.SkiaSharp) | 2.1.1 | mahdiit | Optional SkiaSharp and Svg.Skia SVG to PNG and PDF exporter for Gufel.QrRender. |
| 2026-12-27 09:34:54 | [Mxui.Runtime.OpenSSL.HarmonyOS](https://www.nuget.org/packages/Mxui.Runtime.OpenSSL.HarmonyOS) | 3.5.10 | MicroSugar | Static OpenSSL libraries for .NET cryptography and HTTPS in Mxui apps on Harmon… |
| 2026-12-27 09:37:41 | [navaro-360.MinhaDependencia](https://www.nuget.org/packages/navaro-360.MinhaDependencia) | 0.2.0 | Redwane Jacline | Dependência .NET com deploy e página de estado do sistema para uma API. |
| 2026-12-27 09:55:28 | [GenHook](https://www.nuget.org/packages/GenHook) | 0.1.0 | Shoaib | Lightweight local webhook receiver and JSON-configured mock API server powered… |
| 2026-12-27 09:55:54 | [UncaughtSquirrel.StrideOcclusionSilhouette](https://www.nuget.org/packages/UncaughtSquirrel.StrideOcclusionSilhouette) | 2.0.0 | Uncaught Squirrel | Renders a flat-colored silhouette for entities hidden behind other geometry in… |
| 2026-12-27 09:56:15 | [MutateNet.Testing](https://www.nuget.org/packages/MutateNet.Testing) | 1.0.0-preview8 | Rafsanul Hasan | Helpers for tests that kill mutants. CountingContext shows whether an await goe… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
