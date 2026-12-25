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

## Latest list — 2026-12-25 16:22 UTC

New packages created between 2026-12-25 15:22 UTC and 2026-12-25 16:22 UTC.

[Full CSV](data/new-nuget-packages-2026-12-25T16-22-25-180108Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-25 15:23:01 | [ThermalInk](https://www.nuget.org/packages/ThermalInk) | 4.0.0 | Luke Paireepinart | Community-maintained ESC/POS library for .NET 10/11 (fork of ESC-POS.NET). Impl… |
| 2026-12-25 15:23:14 | [ThermalInk.Imaging](https://www.nuget.org/packages/ThermalInk.Imaging) | 4.0.0 | Luke Paireepinart | Optional broad-format image package for ThermalInk. Uses SkiaSharp to decode We… |
| 2026-12-25 15:31:50 | [DotNetMap.Visualizer](https://www.nuget.org/packages/DotNetMap.Visualizer) | 1.0.1 | Vishal Dodekar | Lightweight ASP.NET Core middleware that visualizes classes, interfaces, enums,… |
| 2026-12-25 15:40:04 | [NwUi.Cli](https://www.nuget.org/packages/NwUi.Cli) | 0.1.0 | Mattias Engman | Adds NetWasm.UI Kit components (styled, accessible, Tailwind CSS v4) to a NetWa… |
| 2026-12-25 15:40:05 | [NwUi.Icons](https://www.nuget.org/packages/NwUi.Icons) | 0.1.0 | Mattias Engman | The Lucide icons as C# values and an Icon component for NetWasm.UI. An app only… |
| 2026-12-25 15:40:05 | [NwUi.Tailwind](https://www.nuget.org/packages/NwUi.Tailwind) | 0.1.0 | Mattias Engman | Tailwind CSS v4 for .NET projects without Node: downloads the pinned standalone… |
| 2026-12-25 15:46:55 | [MyfirstNuget_CBMS](https://www.nuget.org/packages/MyfirstNuget_CBMS) | 1.0.0 | CBMS | CBMS Class Library |
| 2026-12-25 15:48:50 | [SqlTools.QueryBreakdown.SqlAnywhere](https://www.nuget.org/packages/SqlTools.QueryBreakdown.SqlAnywhere) | 0.7.0 | Lambda Associates | SAP SQL Anywhere specific implementations for SqlTools, built on SqlTools.SqlSe… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
