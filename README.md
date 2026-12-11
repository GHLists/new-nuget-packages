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

## Latest list — 2026-12-11 05:22 UTC

New packages created between 2026-12-11 04:20 UTC and 2026-12-11 05:22 UTC.

[Full CSV](data/new-nuget-packages-2026-12-11T05-22-08-484335Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-11 04:28:43 | [Mediana.Containers.Ivf](https://www.nuget.org/packages/Mediana.Containers.Ivf) | 0.1.86 | Vadim Belov | Managed IVF container reader for VP8, VP9 and AV1. |
| 2026-12-11 04:30:12 | [Audit.NupkgRepro](https://www.nuget.org/packages/Audit.NupkgRepro) | 1.0.0 | audit | Local packaging-path verification, marker payload only. |
| 2026-12-11 04:31:28 | [Ryn.Plugins.Http](https://www.nuget.org/packages/Ryn.Plugins.Http) | 0.40.0 | Moh | HTTP fetch plugin for Ryn applications |
| 2026-12-11 04:31:30 | [Ryn.Plugins.Autostart](https://www.nuget.org/packages/Ryn.Plugins.Autostart) | 0.40.0 | Moh | Launch-at-login (autostart) plugin for Ryn: LaunchAgent on macOS, XDG autostart… |
| 2026-12-11 04:31:33 | [Ryn.Plugins.Store](https://www.nuget.org/packages/Ryn.Plugins.Store) | 0.40.0 | Moh | Persistent key-value store plugin for Ryn applications |
| 2026-12-11 04:53:43 | [Starling.Mcp.Browser](https://www.nuget.org/packages/Starling.Mcp.Browser) | 0.8.0 | Cody Mullins | Lets an agent drive a Starling PageSession over the Model Context Protocol (MCP… |
| 2026-12-11 04:58:39 | [MetaFrm.ApiServer.net11.0](https://www.nuget.org/packages/MetaFrm.ApiServer.net11.0) | 11.0.1 | dsun | Meta Framework (Multi platform & Meta management) |
| 2026-12-11 05:02:46 | [Iyume.RoslynMcp](https://www.nuget.org/packages/Iyume.RoslynMcp) | 0.1.0 | iyume | Lightweight, project-level persistent Roslyn semantic daemon and MCP server for… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
