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

## Latest list — 2026-12-25 17:21 UTC

New packages created between 2026-12-25 16:22 UTC and 2026-12-25 17:21 UTC.

[Full CSV](data/new-nuget-packages-2026-12-25T17-21-00-424974Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-25 16:29:16 | [Flare.Components.LikeC4](https://www.nuget.org/packages/Flare.Components.LikeC4) | 0.74.0 | FrigaT | Flare LikeC4 viewer for the Flare Blazor component library: parses the LikeC4 D… |
| 2026-12-25 16:30:44 | [ArmadaAI](https://www.nuget.org/packages/ArmadaAI) | 2.0.0 | jchristn | CLI interface for Armada multi-agent orchestration |
| 2026-12-25 16:37:33 | [PriceListImporter](https://www.nuget.org/packages/PriceListImporter) | 1.1.0 | Dawid | Reads messy supplier price lists (CSV and XLSX): finds the header row, works ou… |
| 2026-12-25 16:41:16 | [Muundo.Client](https://www.nuget.org/packages/Muundo.Client) | 0.1.0 | Kionowo | Thin HTTP client for the muundo analysis server (muundo-server) |
| 2026-12-25 16:49:11 | [LLamaServer.Client](https://www.nuget.org/packages/LLamaServer.Client) | 1.0.0 | worndown | A .NET client for llama-server with model management, chat completions, embeddi… |
| 2026-12-25 16:57:05 | [Octri](https://www.nuget.org/packages/Octri) | 1.0.0 | Octri | Error and performance monitoring for .NET. Reports exceptions with source conte… |
| 2026-12-25 16:57:07 | [Octri.AspNetCore](https://www.nuget.org/packages/Octri.AspNetCore) | 1.0.0 | Octri | ASP.NET Core middleware for Octri monitoring. Times every request, reports unha… |
| 2026-12-25 16:58:25 | [Resto.Front.Api.CambridgeClubPlugin.V9](https://www.nuget.org/packages/Resto.Front.Api.CambridgeClubPlugin.V9) | 1.0.1 | Diakonov Denis | Плагин автоматического запуска повременной тарификации в заказах для Cambridge… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
