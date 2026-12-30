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

## Latest list — 2026-12-30 08:20 UTC

New packages created between 2026-12-30 07:21 UTC and 2026-12-30 08:20 UTC.

[Full CSV](data/new-nuget-packages-2026-12-30T08-20-25-696577Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-30 07:24:27 | [pcr.tceab96ga.file](https://www.nuget.org/packages/pcr.tceab96ga.file) | 1.0.7 | XieWensheng | 这是国产PCR脚本辅助库。 |
| 2026-12-30 07:30:35 | [OpenDevelop.Translations](https://www.nuget.org/packages/OpenDevelop.Translations) | 6.0.0 | LeXtudio Inc. and the transla… | The terms of OpenDevelop in all its languages, for the translation projects of… |
| 2026-12-30 07:46:41 | [Avabook.Service.Contracts](https://www.nuget.org/packages/Avabook.Service.Contracts) | 0.2.0 | Avabook Contributors | Versioned HTTP/JSON contracts for the Avabook loopback service used by the Avab… |
| 2026-12-30 07:46:53 | [Avabook.Service](https://www.nuget.org/packages/Avabook.Service) | 0.2.0 | Avabook Contributors | Client-side loopback HTTP service that exposes a running Avabook workbench to t… |
| 2026-12-30 07:46:55 | [Avabook.Mcp](https://www.nuget.org/packages/Avabook.Mcp) | 0.2.0 | Avabook Contributors | MCP tool layer and stdio/HTTP transport hosting for the Avabook CLI. |
| 2026-12-30 07:46:59 | [Avabook.Cli](https://www.nuget.org/packages/Avabook.Cli) | 0.2.0 | Avabook Contributors | Avabook CLI for discovering running Avabook workbenches and serving the Avabook… |
| 2026-12-30 08:04:47 | [SeliseBlocks.BillingDriver.OS](https://www.nuget.org/packages/SeliseBlocks.BillingDriver.OS) | 4.0.0 | SeliseBlocks | Blocks Billing Driver: billing's operations (accounts, subjects, catalog, subsc… |
| 2026-12-30 08:14:11 | [SDL3-CS.Windows.Net](https://www.nuget.org/packages/SDL3-CS.Windows.Net) | 3.2.0 | Eduard Gushchin | Native SDL_net runtime libraries for SDL3-CS. This package is scoped to Windows. |
| 2026-12-30 08:14:14 | [SDL3-CS.MacOS.Net](https://www.nuget.org/packages/SDL3-CS.MacOS.Net) | 3.2.0 | Eduard Gushchin | Native SDL_net runtime libraries for SDL3-CS. This package is scoped to MacOS. |
| 2026-12-30 08:14:17 | [SDL3-CS.iOS.Net](https://www.nuget.org/packages/SDL3-CS.iOS.Net) | 3.2.0 | Eduard Gushchin | Native SDL_net runtime libraries for SDL3-CS. This package is scoped to iOS. |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
