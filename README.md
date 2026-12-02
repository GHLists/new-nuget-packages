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

## Latest list — 2026-12-02 03:20 UTC

New packages created between 2026-12-02 02:20 UTC and 2026-12-02 03:20 UTC.

[Full CSV](data/new-nuget-packages-2026-12-02T03-20-15-530152Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-02 02:38:05 | [BuildingBlocks.Http](https://www.nuget.org/packages/BuildingBlocks.Http) | 1.0.0 | BuildingBlocks | Building block para padronizar clients HTTP em microserviços: registro via DI/c… |
| 2026-12-02 02:41:45 | [Kdbndp.EntityFrameworkCore.MySql.Ydj](https://www.nuget.org/packages/Kdbndp.EntityFrameworkCore.MySql.Ydj) | 6.1.6.1202 | KingbaseES | 中电科金仓efcore6.0驱动，mysql模式专用 |
| 2026-12-02 02:55:00 | [Starling](https://www.nuget.org/packages/Starling) | 0.1.1 | Cody Mullins | The starling command-line tool. Renders web pages to PNG with the Starling web… |
| 2026-12-02 03:02:12 | [Conformo.Face.Client](https://www.nuget.org/packages/Conformo.Face.Client) | 0.2.0 | Conformo | Cliente HTTP tipado oficial para a API REST Conformo Face (v1). |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
