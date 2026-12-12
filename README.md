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

## Latest list — 2026-12-12 02:20 UTC

New packages created between 2026-12-12 01:19 UTC and 2026-12-12 02:20 UTC.

[Full CSV](data/new-nuget-packages-2026-12-12T02-20-50-467153Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-12 01:22:12 | [Devolutions.PowerShell.SDK.Slim](https://www.nuget.org/packages/Devolutions.PowerShell.SDK.Slim) | 7.6.11 | Devolutions | Runtime for hosting PowerShell |
| 2026-12-12 02:05:25 | [HHO.B2xTranslator](https://www.nuget.org/packages/HHO.B2xTranslator) | 1.0.0 | HuyHo | The shared part of HHO.B2xTranslator.Doc, .Xls and .Ppt, which convert Office 9… |
| 2026-12-12 02:05:28 | [HHO.B2xTranslator.Doc](https://www.nuget.org/packages/HHO.B2xTranslator.Doc) | 1.0.0 | HuyHo | Converts Word 97-2003 documents (.doc) to Office Open XML (.docx), to a file or… |
| 2026-12-12 02:05:31 | [HHO.B2xTranslator.Xls](https://www.nuget.org/packages/HHO.B2xTranslator.Xls) | 1.0.0 | HuyHo | Converts Excel 97-2003 workbooks (.xls) to Office Open XML (.xlsx), to a file o… |
| 2026-12-12 02:05:34 | [HHO.B2xTranslator.Ppt](https://www.nuget.org/packages/HHO.B2xTranslator.Ppt) | 1.0.0 | HuyHo | Converts PowerPoint 97-2003 presentations (.ppt) to Office Open XML (.pptx), to… |
| 2026-12-12 02:13:49 | [WobblyCWAN.ModdingToolkit](https://www.nuget.org/packages/WobblyCWAN.ModdingToolkit) | 0.1.0 | Wobbly-CWAN | Base layer for Wobbly Life BepInEx mods: ToolkitMod base class, GameInfo and ve… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
