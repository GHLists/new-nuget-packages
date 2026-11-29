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

## Latest list — 2026-11-29 05:20 UTC

New packages created between 2026-11-29 04:20 UTC and 2026-11-29 05:20 UTC.

[Full CSV](data/new-nuget-packages-2026-11-29T05-20-30-351127Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-11-29 04:36:45 | [SXM.NetFramework.Payment.Driver](https://www.nuget.org/packages/SXM.NetFramework.Payment.Driver) | 1.0.0 | SXM.com | Single-package multi-gateway payment driver for SXM services: one-call registra… |
| 2026-11-29 04:51:37 | [StringTemplate5.Extensions.DependencyInjection](https://www.nuget.org/packages/StringTemplate5.Extensions.DependencyInjection) | 1.0.0 | Sergey Kalinichenko | Registers a StringTemplate5 template library and renderer with Microsoft.Extens… |
| 2026-11-29 04:51:41 | [StringTemplate5.Abstractions](https://www.nuget.org/packages/StringTemplate5.Abstractions) | 1.0.0 | Sergey Kalinichenko | The interfaces of StringTemplate5: template libraries, templates, renderers, ru… |
| 2026-11-29 04:51:46 | [StringTemplate5](https://www.nuget.org/packages/StringTemplate5) | 1.0.0 | Sergey Kalinichenko | A C# implementation of the StringTemplate 4 template language: template librari… |
| 2026-11-29 04:57:38 | [Kakemono](https://www.nuget.org/packages/Kakemono) | 0.22.2 | Cao Minh Tiến | Convert PDF papers, Word documents, Excel workbooks, EPUB books and web pages t… |
| 2026-11-29 05:02:11 | [MattEland.HopeLab.Avalonia](https://www.nuget.org/packages/MattEland.HopeLab.Avalonia) | 0.1.24 | Matt Eland | The UI pieces the HopeLab Avalonia apps share: applying a shared theme (with an… |
| 2026-11-29 05:02:14 | [MattEland.HopeLab.Avalonia.Connect](https://www.nuget.org/packages/MattEland.HopeLab.Avalonia.Connect) | 0.1.24 | Matt Eland | The connect flow the HopeLab apps that talk to a server share: check the saved… |
| 2026-11-29 05:02:43 | [OneGTMLab.EmailPatternGuess](https://www.nuget.org/packages/OneGTMLab.EmailPatternGuess) | 1.0.0 | OneGTMLab | Lists candidate work email addresses for each row of a CSV (first name, last na… |
| 2026-11-29 05:02:47 | [OneGTMLab.StackCostRollup](https://www.nuget.org/packages/OneGTMLab.StackCostRollup) | 1.0.0 | OneGTMLab | Rolls up a CSV of tool lines (seats, price per seat per month, optional flat mo… |
| 2026-11-29 05:12:24 | [xw.OpenCvSharp4.Barcode](https://www.nuget.org/packages/xw.OpenCvSharp4.Barcode) | 4.11.0 | OpenCvSharp4.Barcode contribu… | 为 OpenCvSharp4 补上 cv::barcode::BarcodeDetector 能力（EAN13/EAN8/UPCA/UPCE 条形码检测与解码… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
