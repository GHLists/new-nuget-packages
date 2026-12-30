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

## Latest list — 2026-12-30 14:21 UTC

New packages created between 2026-12-30 13:18 UTC and 2026-12-30 14:21 UTC.

[Full CSV](data/new-nuget-packages-2026-12-30T14-21-17-222103Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-30 13:19:27 | [RaCoNN.KDTrees](https://www.nuget.org/packages/RaCoNN.KDTrees) | 0.1.0 | Mateusz Skarupski | Nearest-neighbor search over dense points with Euclidean or custom distances an… |
| 2026-12-30 13:23:00 | [TripousJS](https://www.nuget.org/packages/TripousJS) | 1.0.0 | Theodoros Bebekis | JavaScript controls, data binding, editable grids and dialogs for ASP.NET Core… |
| 2026-12-30 13:26:59 | [Pacem.Imaging](https://www.nuget.org/packages/Pacem.Imaging) | 2.0.1-bernini | Cristian Merighi | Fast managed image decoding and encoding, with no native libraries: files to RG… |
| 2026-12-30 13:33:44 | [Componyx.Templates](https://www.nuget.org/packages/Componyx.Templates) | 1.0.0 | Componyx | A dotnet new template for web apps with Componyx.UI and Bindary, with optional… |
| 2026-12-30 13:36:10 | [Vestigium.Helpers.Network.Elevated](https://www.nuget.org/packages/Vestigium.Helpers.Network.Elevated) | 1.0.0 | Vestigium | Cross-platform elevated network helper for Vestigium.Helpers.Network. Runs allo… |
| 2026-12-30 13:40:41 | [Nox.Avalonia.ColorPicker](https://www.nuget.org/packages/Nox.Avalonia.ColorPicker) | 2.1.0 | Ricardo Dalarme | Color field and Nox theme for Avalonia.Controls.ColorPicker. |
| 2026-12-30 13:42:55 | [Ascon.Pilot.ReportCommon](https://www.nuget.org/packages/Ascon.Pilot.ReportCommon) | 26.28.1-alpha | ASCON | This package includes Reports API for FastReport |
| 2026-12-30 13:44:01 | [DragoAnt.Analyzers](https://www.nuget.org/packages/DragoAnt.Analyzers) | 1.1.0 | DragoAnt | Rules for .NET code that people and coding agents write together: each finding… |
| 2026-12-30 13:45:17 | [Tripous.Avalon.Controls](https://www.nuget.org/packages/Tripous.Avalon.Controls) | 7.26.1230.1 | Theodoros Bebekis | GroupGrid, PivotGrid and ChartControl for Avalonia. Build editable grids with g… |
| 2026-12-30 13:50:24 | [Sdcb.SQLite.Static](https://www.nuget.org/packages/Sdcb.SQLite.Static) | 3.55.0 | sdcb | Statically link SQLite into .NET NativeAOT apps on Windows, Linux (glibc and mu… |
| 2026-12-30 13:56:17 | [LyraKit.WebView](https://www.nuget.org/packages/LyraKit.WebView) | 1.0.0 | Timescratch B.V. | The Lyra editor's WebView bridge for .NET: the protocol, LyraEditorController a… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
