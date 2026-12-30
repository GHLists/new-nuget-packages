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

## Latest list — 2026-12-30 09:19 UTC

New packages created between 2026-12-30 08:20 UTC and 2026-12-30 09:19 UTC.

[Full CSV](data/new-nuget-packages-2026-12-30T09-19-03-887057Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-30 08:23:54 | [ManagedCode.GraphRag.Sqlite](https://www.nuget.org/packages/ManagedCode.GraphRag.Sqlite) | 10.0.9 | ManagedCode | Embedded SQLite graph storage for ManagedCode.GraphRag. |
| 2026-12-30 08:38:03 | [FrozenDataGrid.Avalonia](https://www.nuget.org/packages/FrozenDataGrid.Avalonia) | 1.0.0-rc1 | FrozenDataGrid.Avalonia | 可独立引用的 Avalonia 12 原生冻结行、冻结列、多级表头、单列排序、列筛选、列布局快照与剪贴板增强 DataGrid 组合控件库。 |
| 2026-12-30 08:39:28 | [TinyAsr.NET](https://www.nuget.org/packages/TinyAsr.NET) | 1.0.1 | SeNS | Offline speech recognition in pure C#: a port of tinyasr. No native libraries a… |
| 2026-12-30 08:39:30 | [TinyAsr.NET.Models.EnRuUk](https://www.nuget.org/packages/TinyAsr.NET.Models.EnRuUk) | 1.0.1 | SeNS | English, Russian and Ukrainian model for TinyAsr.NET (34 MB), with the Silero v… |
| 2026-12-30 08:43:58 | [Stellaegis.Secrets.SqlServer](https://www.nuget.org/packages/Stellaegis.Secrets.SqlServer) | 5.1.0 | FRi | Stellaegis ISecretsProvider implementation using a SQL Server table as a self-h… |
| 2026-12-30 08:51:39 | [LeXtudio.WinUISurface](https://www.nuget.org/packages/LeXtudio.WinUISurface) | 0.8.0 | LeXtudio, Microsoft Corporati… | The WinUI Surface renderer and SurfaceProvisioner from microsoft/WinAppVSCE (pr… |
| 2026-12-30 08:52:55 | [SimpleAvalonia.Template](https://www.nuget.org/packages/SimpleAvalonia.Template) | 1.0.0 | devforpiba | A dotnet new template for a minimal Avalonia desktop app with a text box and a… |
| 2026-12-30 09:01:39 | [OpenCAD2D.Mgd](https://www.nuget.org/packages/OpenCAD2D.Mgd) | 7.0.0 | Nguyen Thang | Runs C# tools written for AutoCAD in OpenCAD2D. Not affiliated with Autodesk. |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
