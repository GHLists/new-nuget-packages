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

## Latest list — 2026-12-31 11:19 UTC

New packages created between 2026-12-31 10:20 UTC and 2026-12-31 11:19 UTC.

[Full CSV](data/new-nuget-packages-2026-12-31T11-19-43-688329Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-31 10:40:39 | [CsPython](https://www.nuget.org/packages/CsPython) | 0.1.0 | guitarrapc | CPython for .NET without a native library or a WebAssembly runtime: the interpr… |
| 2026-12-31 10:43:11 | [BitSpan](https://www.nuget.org/packages/BitSpan) | 1.0.0-beta1 | EH500_Kintarou | A lightweight .NET library for efficient bit-level operations on Span and ReadO… |
| 2026-12-31 10:51:21 | [SXM.NetFramework.Auditing](https://www.nuget.org/packages/SXM.NetFramework.Auditing) | 1.0.0 | SXM.NetFramework.Auditing | Central, fully-managed audit log for SXM backend services: the star-schema audi… |
| 2026-12-31 11:09:19 | [GeometryRecognition](https://www.nuget.org/packages/GeometryRecognition) | 0.1.0 | CJKmkp | Pure C# hand-drawn 2D and topology-supported projected 3D geometry recognition… |
| 2026-12-31 11:11:37 | [TreeDataGrid.Abstractions](https://www.nuget.org/packages/TreeDataGrid.Abstractions) | 1.0.0 | Wiesław Šoltés | Shared framework-neutral TreeDataGrid core (.NET 8+, zero UI dependencies) for… |
| 2026-12-31 11:11:39 | [TreeDataGrid.WinUI](https://www.nuget.org/packages/TreeDataGrid.WinUI) | 1.0.0 | Wiesław Šoltés | Independent TreeDataGrid control for WinUI 3 / Windows App SDK 1.7+ (Windows SD… |
| 2026-12-31 11:11:40 | [TreeDataGrid.A](https://www.nuget.org/packages/TreeDataGrid.A) | 1.0.0 | Wiesław Šoltés | Independent TreeDataGrid control for Avalonia® 12.2+ (.NET 8+) over shared Tree… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
