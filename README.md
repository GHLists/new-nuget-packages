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

## Latest list — 2026-12-26 07:19 UTC

New packages created between 2026-12-26 06:20 UTC and 2026-12-26 07:19 UTC.

[Full CSV](data/new-nuget-packages-2026-12-26T07-19-13-891813Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-26 06:21:08 | [Zefirin.Client](https://www.nuget.org/packages/Zefirin.Client) | 0.1.0 | lllggghhhaaaa | Client for the files of a Zefirin project. |
| 2026-12-26 06:21:27 | [Zefirin.Contracts](https://www.nuget.org/packages/Zefirin.Contracts) | 0.1.0 | lllggghhhaaaa | What Zefirin's API sends and receives. Used by Zefirin.Client. |
| 2026-12-26 06:23:05 | [BioLabRun.Sdk](https://www.nuget.org/packages/BioLabRun.Sdk) | 0.1.0 | BioLab.run | Client for the BioLab.run public API: workspaces, projects, samples, files, run… |
| 2026-12-26 06:29:42 | [Fdw.Services.Organizations](https://www.nuget.org/packages/Fdw.Services.Organizations) | 1.12.0 | Fdw Team | Development tools and utilities for the Fdw ecosystem. |
| 2026-12-26 06:30:16 | [Fdw.Services.Tenants](https://www.nuget.org/packages/Fdw.Services.Tenants) | 1.12.0 | Fdw Team | Development tools and utilities for the Fdw ecosystem. |
| 2026-12-26 06:52:10 | [RoguelikeToolkit.HexGrid](https://www.nuget.org/packages/RoguelikeToolkit.HexGrid) | 0.1.0 | RoguelikeToolkit Contributors | Hex grid building blocks for turn-based games: axial coordinates, rectangular m… |
| 2026-12-26 07:03:01 | [PyNet.Modules.PyYaml](https://www.nuget.org/packages/PyNet.Modules.PyYaml) | 6.0.5 | Roman Lytvyn | YAML 1.1 parser and emitter for .NET with the same scanner, parser, resolver, c… |
| 2026-12-26 07:05:07 | [Com.Mauimazing.AppIcon](https://www.nuget.org/packages/Com.Mauimazing.AppIcon) | 0.1.0 | mauimazing | Alternate app icons for .NET MAUI: switch the home screen icon of your app at r… |
| 2026-12-26 07:14:31 | [MasonLab.Webhooks.Signatures.Redis](https://www.nuget.org/packages/MasonLab.Webhooks.Signatures.Redis) | 0.1.0 | MasonLab | An atomic Redis replay guard for MasonLab.Webhooks.Signatures.AspNetCore: each… |
| 2026-12-26 07:14:32 | [MasonLab.Webhooks.Signatures.AspNetCore](https://www.nuget.org/packages/MasonLab.Webhooks.Signatures.AspNetCore) | 0.1.0 | MasonLab | Verify incoming webhook signatures in ASP.NET Core before model binding: one [W… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
