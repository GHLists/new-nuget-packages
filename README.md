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

## Latest list — 2026-12-12 15:22 UTC

New packages created between 2026-12-12 14:19 UTC and 2026-12-12 15:22 UTC.

[Full CSV](data/new-nuget-packages-2026-12-12T15-22-05-466652Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-12 14:23:32 | [AnkitGarg.RandomMcp](https://www.nuget.org/packages/AnkitGarg.RandomMcp) | 0.1.1-beta | MyMCPServer | MCP server that generates random numbers in a given range. Built with the MCP C… |
| 2026-12-12 14:28:27 | [ActaDB](https://www.nuget.org/packages/ActaDB) | 0.1.0 | ActaDB | ActaDB is an embedded event store for .NET with conditional appends. |
| 2026-12-12 14:31:36 | [Atomtick.ZCommon](https://www.nuget.org/packages/Atomtick.ZCommon) | 2026.12.12.1 | atomtick | Package Description |
| 2026-12-12 14:38:35 | [Provident.Foundations.WinForms.Controls](https://www.nuget.org/packages/Provident.Foundations.WinForms.Controls) | 11.92.1 | Sam Jones | A general-purpose Windows UI Controls library for Desktop Applications. |
| 2026-12-12 14:43:14 | [OBaseLogin](https://www.nuget.org/packages/OBaseLogin) | 27.0.8 | Oesam Technology | OBase Framework - The OBase sign-in page (four styles, light, dark or auto mode… |
| 2026-12-12 14:46:34 | [RealESRGANAnime.Core](https://www.nuget.org/packages/RealESRGANAnime.Core) | 1.0.0 | 516018579 | Package Description |
| 2026-12-12 14:46:49 | [RealESRGANAnime.Models.AnimeVideoV3](https://www.nuget.org/packages/RealESRGANAnime.Models.AnimeVideoV3) | 1.0.0 | 516018579 | Embedded Real-ESRGAN animevideov3 generator (SRVGGNetCompact, fp16, ~1.2 MB) fo… |
| 2026-12-12 14:46:55 | [RealESRGANAnime.Models.X4PlusAnime6B](https://www.nuget.org/packages/RealESRGANAnime.Models.X4PlusAnime6B) | 1.0.0 | 516018579 | Embedded Real-ESRGAN x4plus anime 6B generator (RRDBNet, fp16, ~8.6 MB) for Rea… |
| 2026-12-12 14:49:49 | [Http.WCF.SoapClient](https://www.nuget.org/packages/Http.WCF.SoapClient) | 1.0.0 | Li Wei | Lightweight SOAP 1.2 over HTTP client helpers and minimal API endpoints that fo… |
| 2026-12-12 14:56:34 | [ArturRios.Billing.Testing](https://www.nuget.org/packages/ArturRios.Billing.Testing) | 0.1.0 | Artur Rios | The conformance test kit of the ArturRios.Billing family: the contract tests ev… |
| 2026-12-12 15:01:41 | [AIGuiders.Platform.Modeling.Graphs](https://www.nuget.org/packages/AIGuiders.Platform.Modeling.Graphs) | 0.2.0 | AI Guiders | Pure, zero-IO parametric Graph and ordered Syntax-Tree kernel (traversal, Tarja… |
| 2026-12-12 15:08:28 | [YuuSaku.Buffers.LazyMemoryStream](https://www.nuget.org/packages/YuuSaku.Buffers.LazyMemoryStream) | 1.0.0 | LazyMemoryStream | `LazyMemoryStream` is a high-performance .NET stream implementation that reserv… |
| 2026-12-12 15:10:25 | [TimDinh.IgMarkets.Cli](https://www.nuget.org/packages/TimDinh.IgMarkets.Cli) | 1.0.0 | Tim Dinh | A command-line client for IG Markets, with secure OS credential storage and nat… |
| 2026-12-12 15:10:45 | [TimDinh.IgMarkets.Cli.osx-arm64](https://www.nuget.org/packages/TimDinh.IgMarkets.Cli.osx-arm64) | 1.0.0 | Tim Dinh | A command-line client for IG Markets, with secure OS credential storage and nat… |
| 2026-12-12 15:13:24 | [LibCourseSchedule](https://www.nuget.org/packages/LibCourseSchedule) | 0.3.0 | LibCourseSchedule contributors | .NET bindings for LibCourseSchedule, a cross-format course schedule parser and… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
