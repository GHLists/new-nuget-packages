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

## Latest list — 2026-12-21 03:44 UTC

New packages created between 2026-12-21 02:19 UTC and 2026-12-21 03:44 UTC.

[Full CSV](data/new-nuget-packages-2026-12-21T03-44-43-063486Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-21 02:19:03 | [M.Simple.Excel](https://www.nuget.org/packages/M.Simple.Excel) | 1.0.0.1 | Mr.Sunny | Streaming XLSX import and export using only .NET libraries. |
| 2026-12-21 02:21:09 | [ElBruno.MAF.Swarm](https://www.nuget.org/packages/ElBruno.MAF.Swarm) | 0.1.0 | Bruno Capuano | In-process collaboration for Microsoft Agent Framework agents using a shared Bl… |
| 2026-12-21 02:21:11 | [ElBruno.MAF.Swarm.Dashboard](https://www.nuget.org/packages/ElBruno.MAF.Swarm.Dashboard) | 0.1.0 | Bruno Capuano | Reusable Blazor components that visualize ElBruno.MAF.Swarm executions in real… |
| 2026-12-21 02:27:40 | [Keel](https://www.nuget.org/packages/Keel) | 1.0.0 | CleanArchitectureTemplate | Reusable Clean Architecture building blocks: base entity and enumeration, repos… |
| 2026-12-21 02:36:56 | [Kaybyshev.TextTools](https://www.nuget.org/packages/Kaybyshev.TextTools) | 1.0.0 | Кайбышев | Package Description |
| 2026-12-21 02:37:55 | [CDCD.Charging.Mqtt](https://www.nuget.org/packages/CDCD.Charging.Mqtt) | 1.3.16 | CDCD.Charging.Mqtt | Package Description |
| 2026-12-21 02:53:08 | [Pons.Omdb](https://www.nuget.org/packages/Pons.Omdb) | 1.4.0 | novama | Read-only OMDb client for title search and IMDb identity lookup. |
| 2026-12-21 02:54:12 | [Unnamed.Security.SignedRequests](https://www.nuget.org/packages/Unnamed.Security.SignedRequests) | 0.1.0 | Unnamed Software LLC | Package Description |
| 2026-12-21 02:54:13 | [Unnamed.Security.SignedRequests.Client](https://www.nuget.org/packages/Unnamed.Security.SignedRequests.Client) | 0.1.0 | Unnamed Software LLC | Package Description |
| 2026-12-21 02:54:14 | [Unnamed.Security.SignedRequests.Server](https://www.nuget.org/packages/Unnamed.Security.SignedRequests.Server) | 0.1.0 | Unnamed Software LLC | Package Description |
| 2026-12-21 03:00:35 | [Csfmt.Tool](https://www.nuget.org/packages/Csfmt.Tool) | 0.1.2 | csfmt contributors | Native pure-Rust C# formatter, linter, metadata reader, and LSP server (drop-in… |
| 2026-12-21 03:11:04 | [Kanject.Core.Api.OpenApi](https://www.nuget.org/packages/Kanject.Core.Api.OpenApi) | 1.0.0 | Akinsanya Omogbolahan | Kanject Core API OpenAPI conventions, proxy-safe server configuration, envelope… |
| 2026-12-21 03:12:29 | [WASU.Plugin.Camera](https://www.nuget.org/packages/WASU.Plugin.Camera) | 26.1221.11 | WASU.Plugin.Camera | Package Description |
| 2026-12-21 03:17:59 | [Zpc.SOA.Models](https://www.nuget.org/packages/Zpc.SOA.Models) | 1.0.0 | Zpc.SOA.Models | Package Description |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
