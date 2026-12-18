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

## Latest list — 2026-12-18 23:20 UTC

New packages created between 2026-12-18 22:22 UTC and 2026-12-18 23:20 UTC.

[Full CSV](data/new-nuget-packages-2026-12-18T23-20-48-792975Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-18 22:30:32 | [ATK.TypeForge](https://www.nuget.org/packages/ATK.TypeForge) | 2.0.0 | Alexander Tkacuk | Code generator for automatic generation of TypeScript, PHP, Python and Rust typ… |
| 2026-12-18 22:57:33 | [Loomwork.Client](https://www.nuget.org/packages/Loomwork.Client) | 0.1.0 | Loomwork | Typed .NET client for the Loomwork headless CMS API, with SEO head-tag renderin… |
| 2026-12-18 23:02:56 | [Chd.Scada.Historian](https://www.nuget.org/packages/Chd.Scada.Historian) | 10.0.0 | Mehmet Yoldaş, CHD Team | Bounded tag-history buffer, TimescaleDB binary COPY writer, and parameterized t… |
| 2026-12-18 23:04:12 | [RESTworld.Templates](https://www.nuget.org/packages/RESTworld.Templates) | 1.0.0 | wertzui | Templates for dotnet new and Visual Studio to create a RESTworld solution (API,… |
| 2026-12-18 23:09:10 | [Infrablack.Shebrat.LP](https://www.nuget.org/packages/Infrablack.Shebrat.LP) | 0.0.2 | Wortex17 | The Shebrat launchpad: a common host setup for getting new applications based o… |
| 2026-12-18 23:09:11 | [Infrablack.Shebrat.Core](https://www.nuget.org/packages/Infrablack.Shebrat.Core) | 0.0.2 | Wortex17 | Core libraries of Shebrat for building applications on the .NET generic host: h… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
