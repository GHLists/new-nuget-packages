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

## Latest list — 2026-12-05 09:21 UTC

New packages created between 2026-12-05 08:18 UTC and 2026-12-05 09:21 UTC.

[Full CSV](data/new-nuget-packages-2026-12-05T09-21-31-634826Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-05 08:24:58 | [ChsBuffer.Avalonia.AppHost.Skia4](https://www.nuget.org/packages/ChsBuffer.Avalonia.AppHost.Skia4) | 12.0.8 | ChsBuffer | Prelinked Avalonia apphost/singlefilehost template package for .NET 10 and .NET… |
| 2026-12-05 08:25:00 | [ChsBuffer.Avalonia.AppHost.Skia4.linux-musl-arm64](https://www.nuget.org/packages/ChsBuffer.Avalonia.AppHost.Skia4.linux-musl-arm64) | 12.0.8 | ChsBuffer | Prelinked Avalonia apphost/singlefilehost templates for linux-musl-arm64 (net10… |
| 2026-12-05 08:25:04 | [ChsBuffer.Avalonia.AppHost.Skia4.linux-musl-x64](https://www.nuget.org/packages/ChsBuffer.Avalonia.AppHost.Skia4.linux-musl-x64) | 12.0.8 | ChsBuffer | Prelinked Avalonia apphost/singlefilehost templates for linux-musl-x64 (net10.0… |
| 2026-12-05 08:25:13 | [ChsBuffer.Avalonia.AppHost.Skia4.linux-x64](https://www.nuget.org/packages/ChsBuffer.Avalonia.AppHost.Skia4.linux-x64) | 12.0.8 | ChsBuffer | Prelinked Avalonia apphost/singlefilehost templates for linux-x64 (net10.0, net… |
| 2026-12-05 08:25:16 | [ChsBuffer.Avalonia.AppHost.Skia4.win-x64](https://www.nuget.org/packages/ChsBuffer.Avalonia.AppHost.Skia4.win-x64) | 12.0.8 | ChsBuffer | Prelinked Avalonia apphost/singlefilehost templates for win-x64 (net10.0, net11… |
| 2026-12-05 08:25:28 | [ChsBuffer.Avalonia.AppHost.Skia4.win-arm64](https://www.nuget.org/packages/ChsBuffer.Avalonia.AppHost.Skia4.win-arm64) | 12.0.8 | ChsBuffer | Prelinked Avalonia apphost/singlefilehost templates for win-arm64 (net10.0, net… |
| 2026-12-05 08:54:31 | [HeroASTM01.DX](https://www.nuget.org/packages/HeroASTM01.DX) | 1.1.8 | X2031 | Package Description |
| 2026-12-05 08:54:49 | [HeroASTM02.DX](https://www.nuget.org/packages/HeroASTM02.DX) | 1.1.8 | X2031 | Package Description |
| 2026-12-05 08:58:17 | [Iwxxm.Net.Export.GeoPackage](https://www.nuget.org/packages/Iwxxm.Net.Export.GeoPackage) | 1.1.0 | 0neTX | Optional Iwxxm.Net add-on that exports parsed IWXXM 2025-2 documents (METAR, SP… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
