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

## Latest list — 2026-12-17 09:20 UTC

New packages created between 2026-12-17 08:19 UTC and 2026-12-17 09:20 UTC.

[Full CSV](data/new-nuget-packages-2026-12-17T09-20-17-185253Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-17 08:28:34 | [AvaloniaRouter](https://www.nuget.org/packages/AvaloniaRouter) | 1.0.0-preview | Xioa_nu | 面向 Avalonia 12 的路由库，支持嵌套导航、路由守卫、页面缓存和 Native AOT，内置 C# 源生成器。 |
| 2026-12-17 08:29:17 | [AvaloniaRouter.DependencyInjection](https://www.nuget.org/packages/AvaloniaRouter.DependencyInjection) | 1.0.0-preview | Xioa_nu | AvaloniaRouter 的 Microsoft.Extensions.DependencyInjection 集成，支持按键解析、窗口路由器和独立页面作… |
| 2026-12-17 08:40:00 | [Catglobe.CgScript.EditorSupport.Monaco.AspNet](https://www.nuget.org/packages/Catglobe.CgScript.EditorSupport.Monaco.AspNet) | 2.33.0 | Dennis Haney | Monaco editor browser bundle with CgScript (.cgs) and QSL (.qsl) LSP support, d… |
| 2026-12-17 08:43:06 | [Fuaran.Compute.VectorAlgebra](https://www.nuget.org/packages/Fuaran.Compute.VectorAlgebra) | 0.56.0 | Andrew J. Willshire | Fuaran.Compute.VectorAlgebra — the small fixed-size vectors and matrices graphi… |
| 2026-12-17 08:43:07 | [Fuaran.Compute.Probability](https://www.nuget.org/packages/Fuaran.Compute.Probability) | 0.56.0 | Andrew J. Willshire | Fuaran.Compute.Probability — pinned stochastic processes, starting with discret… |
| 2026-12-17 08:43:08 | [Fuaran.Compute.Describe](https://www.nuget.org/packages/Fuaran.Compute.Describe) | 0.56.0 | Andrew J. Willshire | Fuaran.Compute.Describe — a method card for every method the Fuaran.Compute mat… |
| 2026-12-17 08:43:09 | [Fuaran.Compute.Numbers](https://www.nuget.org/packages/Fuaran.Compute.Numbers) | 0.56.0 | Andrew J. Willshire | Fuaran.Compute.Numbers — the four kinds of value signals, circuits and control… |
| 2026-12-17 08:43:09 | [Fuaran.Compute.Queueing](https://www.nuget.org/packages/Fuaran.Compute.Queueing) | 0.56.0 | Andrew J. Willshire | Fuaran.Compute.Queueing — pinned results for systems in which nobody waits: eve… |
| 2026-12-17 09:06:44 | [TesseractOCR.ImageMagick](https://www.nuget.org/packages/TesseractOCR.ImageMagick) | 1.0.5 | Kees van Spelde | Optional bidirectional Magick.NET Q8 and Leptonica Pix image conversion extensi… |
| 2026-12-17 09:07:01 | [TesseractOCR.Drawing](https://www.nuget.org/packages/TesseractOCR.Drawing) | 1.0.5 | Kees van Spelde | Windows-only System.Drawing.Bitmap extensions for TesseractOCR. Convert Bitmap… |
| 2026-12-17 09:07:25 | [TesseractOCR.SkiaSharp](https://www.nuget.org/packages/TesseractOCR.SkiaSharp) | 1.0.5 | Kees van Spelde | Optional bidirectional SkiaSharp SKBitmap and Leptonica Pix image conversion ex… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
