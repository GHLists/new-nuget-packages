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

## Latest list — 2026-12-25 22:19 UTC

New packages created between 2026-12-25 21:22 UTC and 2026-12-25 22:19 UTC.

[Full CSV](data/new-nuget-packages-2026-12-25T22-19-56-802705Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-25 21:27:37 | [OpenCAD2D.Viewer](https://www.nuget.org/packages/OpenCAD2D.Viewer) | 5.0.0 | Nguyen Thang | A control for WPF, usable in Windows Forms through ElementHost, that shows a dr… |
| 2026-12-25 21:33:29 | [Tralys.Tasks](https://www.nuget.org/packages/Tralys.Tasks) | 0.1.0 | Tralys.Tasks contributors | Async for single-threaded loops: pooled ValueTask promises that resume on the l… |
| 2026-12-25 21:33:30 | [Tralys.Tasks.Testing](https://www.nuget.org/packages/Tralys.Tasks.Testing) | 0.1.0 | Tralys.Tasks contributors | What a loop built on Tralys.Tasks is tested with: the contract every loop has t… |
| 2026-12-25 22:02:04 | [TKWF.Domain.Linq2Db](https://www.nuget.org/packages/TKWF.Domain.Linq2Db) | 4.10.208 | LoongBa.cn 龙爸出品 | TKWF linq2db 6.6 支持（.NET 10；DAC / ORM 中性查询聚合适配 / SQLite 官验 + PostgreSQL env-gat… |
| 2026-12-25 22:02:05 | [TKWF.Domain.SqlSugar](https://www.nuget.org/packages/TKWF.Domain.SqlSugar) | 4.10.208 | LoongBa.cn 龙爸出品 | TKWF SqlSugar ORM 集成（SqlSugarCore 5.1.4.222 硬锁；能力档位 ProprietaryQueryable，不作 Gra… |
| 2026-12-25 22:13:52 | [Versioneer.Tool.win-x64](https://www.nuget.org/packages/Versioneer.Tool.win-x64) | 0.1.0-u20261225-215… | Kim Hugener-Ohlsen | vnr, the Versioneer client: numbers a package build from the repository's relea… |
| 2026-12-25 22:13:54 | [Versioneer.Tool.linux-x64](https://www.nuget.org/packages/Versioneer.Tool.linux-x64) | 0.1.0-u20261225-215… | Kim Hugener-Ohlsen | vnr, the Versioneer client: numbers a package build from the repository's relea… |
| 2026-12-25 22:13:56 | [Versioneer.Tool.linux-arm64](https://www.nuget.org/packages/Versioneer.Tool.linux-arm64) | 0.1.0-u20261225-215… | Kim Hugener-Ohlsen | vnr, the Versioneer client: numbers a package build from the repository's relea… |
| 2026-12-25 22:13:57 | [Versioneer.Tool.linux-musl-x64](https://www.nuget.org/packages/Versioneer.Tool.linux-musl-x64) | 0.1.0-u20261225-215… | Kim Hugener-Ohlsen | vnr, the Versioneer client: numbers a package build from the repository's relea… |
| 2026-12-25 22:13:59 | [Versioneer.Tool.linux-musl-arm64](https://www.nuget.org/packages/Versioneer.Tool.linux-musl-arm64) | 0.1.0-u20261225-215… | Kim Hugener-Ohlsen | vnr, the Versioneer client: numbers a package build from the repository's relea… |
| 2026-12-25 22:14:00 | [Versioneer.Tool.osx-arm64](https://www.nuget.org/packages/Versioneer.Tool.osx-arm64) | 0.1.0-u20261225-215… | Kim Hugener-Ohlsen | vnr, the Versioneer client: numbers a package build from the repository's relea… |
| 2026-12-25 22:14:02 | [Versioneer.Tool.any](https://www.nuget.org/packages/Versioneer.Tool.any) | 0.1.0-u20261225-215… | Kim Hugener-Ohlsen | vnr, the Versioneer client: numbers a package build from the repository's relea… |
| 2026-12-25 22:15:04 | [S3Sharp](https://www.nuget.org/packages/S3Sharp) | 1.0.0 | GXR | Lightweight, high-performance, NativeAOT-ready S3-compatible client for .NET (M… |
| 2026-12-25 22:15:17 | [S3Sharp.TouchSocket](https://www.nuget.org/packages/S3Sharp.TouchSocket) | 1.0.0 | GXR | TouchSocket.Http transport provider for S3Sharp — enables high-performance pool… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
