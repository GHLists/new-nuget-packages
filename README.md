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

## Latest list — 2026-11-30 07:21 UTC

New packages created between 2026-11-30 06:20 UTC and 2026-11-30 07:21 UTC.

[Full CSV](data/new-nuget-packages-2026-11-30T07-21-16-042934Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-11-30 06:20:53 | [AtomUI.Icons.Int](https://www.nuget.org/packages/AtomUI.Icons.Int) | 6.3.1 | Qinware | JetBrains Int UI icon package for Avalonia and AtomUI. |
| 2026-11-30 06:21:20 | [AtomUI.Fonts.Inter](https://www.nuget.org/packages/AtomUI.Fonts.Inter) | 6.3.1 | Qinware | Embedded Inter UI fonts for Avalonia and AtomUI Int design language. |
| 2026-11-30 06:21:22 | [AtomUI.Fonts.JetBrainsMono](https://www.nuget.org/packages/AtomUI.Fonts.JetBrainsMono) | 6.3.1 | Qinware | Embedded JetBrains Mono code fonts for Avalonia and AtomUI Int design language. |
| 2026-11-30 06:21:23 | [AtomUI.Controls.Themes.Int](https://www.nuget.org/packages/AtomUI.Controls.Themes.Int) | 6.3.1 | Qinware | Int UI values for shared AtomUI controls. |
| 2026-11-30 06:21:24 | [AtomUI.Desktop.Controls.Themes.Int](https://www.nuget.org/packages/AtomUI.Desktop.Controls.Themes.Int) | 6.3.1 | Qinware | Int UI values for AtomUI desktop controls. |
| 2026-11-30 06:21:26 | [AtomUI.Desktop.Controls.ColorPicker.Themes.Int](https://www.nuget.org/packages/AtomUI.Desktop.Controls.ColorPicker.Themes.Int) | 6.3.1 | Qinware | Int UI values for AtomUI ColorPicker controls. |
| 2026-11-30 06:21:32 | [AtomUI.Desktop.Controls.DataGrid.Themes.Int](https://www.nuget.org/packages/AtomUI.Desktop.Controls.DataGrid.Themes.Int) | 6.3.1 | Qinware | Int UI values for AtomUI DataGrid controls. |
| 2026-11-30 06:22:39 | [Hakiri](https://www.nuget.org/packages/Hakiri) | 0.3.1 | Jattac | Hakiri in one package: the AI interop contract, tool catalog, OpenAI-compatible… |
| 2026-11-30 06:23:52 | [Oakrey.Applications.Settings.Secure](https://www.nuget.org/packages/Oakrey.Applications.Settings.Secure) | 8.0.0 | Oakrey | Readable JSON secure settings service for critical values stored in SecuredSett… |
| 2026-11-30 06:24:04 | [Oakrey.Applications.UserRoles](https://www.nuget.org/packages/Oakrey.Applications.UserRoles) | 8.0.0 | Oakrey | User and role provider for application privileges, role tokens, audit identity… |
| 2026-11-30 06:31:23 | [ShadPay.Sdk](https://www.nuget.org/packages/ShadPay.Sdk) | 1.2.0 | ShadPay | Official .NET client library for the ShadPay merchant API (/v1). All amounts ar… |
| 2026-11-30 06:40:50 | [Temp.Vision.UI](https://www.nuget.org/packages/Temp.Vision.UI) | 1.1.1130.339 | Temp.Vision.UI | Package Description |
| 2026-11-30 06:41:53 | [Bzbs.NetCore.Common.Seq](https://www.nuget.org/packages/Bzbs.NetCore.Common.Seq) | 4.3.4 | Buzzebees | Buzzebees Common Library - SEQ structured logging with Serilog. Supports config… |
| 2026-11-30 06:55:45 | [GitHubMetaLib](https://www.nuget.org/packages/GitHubMetaLib) | 1.0.1 | David Jones | Shared library for GitHub traffic API access, SQLite data access, and secure PA… |
| 2026-11-30 07:03:25 | [EncDotNet.S100.Datasets.Nis](https://www.nuget.org/packages/EncDotNet.S100.Datasets.Nis) | 0.31.0 | Phillip Hoff | Reads an Esri ArcGIS Maritime S-57 Nautical Information System (NIS) and conver… |
| 2026-11-30 07:07:42 | [C1.Blazor.ColorPicker.Cn](https://www.nuget.org/packages/C1.Blazor.ColorPicker.Cn) | 10.0.20262.75-beta | GrapeCity Software, Inc. | Using ComponentOne ColorPicker™ for Blazor, select colors from professionally-d… |
| 2026-11-30 07:07:52 | [C1.Blazor.Diagram.Cn](https://www.nuget.org/packages/C1.Blazor.Diagram.Cn) | 10.0.20262.75-beta | GrapeCity Software, Inc. | Flexchart是笛卡尔图表控件。 支持line, area, scatter, bubble, candle, column, bar 和 HLOCHLO… |
| 2026-11-30 07:08:35 | [Nai.AvalonEdit](https://www.nuget.org/packages/Nai.AvalonEdit) | 1.1.1 | linuxsand | Nai.AvalonEdit 是一个通用、开箱即用的 C# 代码编辑器控件库（基于 ICSharpCode.AvalonEdit 与 NRefactory），… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
