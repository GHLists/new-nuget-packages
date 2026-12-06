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

## Latest list — 2026-12-06 17:21 UTC

New packages created between 2026-12-06 16:20 UTC and 2026-12-06 17:21 UTC.

[Full CSV](data/new-nuget-packages-2026-12-06T17-21-50-939954Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-06 16:20:04 | [ImgCs](https://www.nuget.org/packages/ImgCs) | 0.1.0 | SuperLee | 纯托管 C# 图像编解码库：13 种格式、NativeAOT 优先、零分配 span 入口。 |
| 2026-12-06 16:20:04 | [ImgCs.Abstractions](https://www.nuget.org/packages/ImgCs.Abstractions) | 0.1.0 | SuperLee | ImgCs 的公开契约：格式枚举、请求/结果结构、错误码与能力表。 |
| 2026-12-06 16:36:39 | [Base32Key.Tool](https://www.nuget.org/packages/Base32Key.Tool) | 3.3.0 | ducminhquan | Command line tool for Base32Key: encode, decode, validate and generate human-fr… |
| 2026-12-06 16:36:39 | [Base32Key](https://www.nuget.org/packages/Base32Key) | 3.3.0 | ducminhquan | Human-friendly Base32 keys with a check digit per group, such as 222ET-3ZZGN: p… |
| 2026-12-06 16:46:44 | [Jimm98y.Concentus](https://www.nuget.org/packages/Jimm98y.Concentus) | 2.2.3 | Logan Stromberg, jimm98y | This package is a portable C# implementation of the Opus audio compression code… |
| 2026-12-06 16:53:16 | [OSKHtmlToPdf](https://www.nuget.org/packages/OSKHtmlToPdf) | 0.9.0 | Samuele Gaggioli | Converts HTML pages to PDF documents and images with headless Chromium: multipl… |
| 2026-12-06 16:53:39 | [OSKHtmlToPdf.Cli](https://www.nuget.org/packages/OSKHtmlToPdf.Cli) | 0.9.0 | Samuele Gaggioli | Command line program that converts HTML pages to PDF documents and images with… |
| 2026-12-06 17:01:54 | [WidgetBoard.Blazor](https://www.nuget.org/packages/WidgetBoard.Blazor) | 0.0.1 | Michael Gerber | Blazor dashboard component with view and edit modes, extensible widgets, widget… |
| 2026-12-06 17:06:40 | [Tubatools.Whiteboard](https://www.nuget.org/packages/Tubatools.Whiteboard) | 1.3.2 | 图吧工具箱 | 白板：近乎无限的全屏教学画布，五种常用笔刷、压感触控、多页、缩放平移、可选择缩放笔迹、函数与几何图形直接笔迹、便签、直尺、预设/纯色/图片/黑板背景、双指手势… |
| 2026-12-06 17:11:45 | [MoodleTestGen](https://www.nuget.org/packages/MoodleTestGen) | 0.1.0 | Anton C. | Quiz authoring and Moodle XML export. |
| 2026-12-06 17:11:46 | [MoodleTestGen.Abstractions](https://www.nuget.org/packages/MoodleTestGen.Abstractions) | 0.1.0 | Anton C. | Shared MoodleTestGen value types and interfaces. |
| 2026-12-06 17:11:47 | [MoodleTestGen.Cli](https://www.nuget.org/packages/MoodleTestGen.Cli) | 0.1.0 | Anton C. | Command line runner for MoodleTestGen drivers. |
| 2026-12-06 17:11:49 | [MoodleTestGen.Moodle](https://www.nuget.org/packages/MoodleTestGen.Moodle) | 0.1.0 | Anton C. | Playwright automation that applies a MoodleTestGen Quiz to a live Moodle course. |
| 2026-12-06 17:11:50 | [MoodleTestGen.Print](https://www.nuget.org/packages/MoodleTestGen.Print) | 0.1.0 | Anton C. | Print exam and DOCX template conversion support for MoodleTestGen. |
| 2026-12-06 17:13:30 | [XZC.StudyAbroad.Audit](https://www.nuget.org/packages/XZC.StudyAbroad.Audit) | 1.0.0 | XZC Academic Research Group | Empirical 2026-2027 China study-abroad agency contract transparency dataset, 12… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
