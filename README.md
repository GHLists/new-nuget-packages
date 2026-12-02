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

## Latest list — 2026-12-02 10:19 UTC

New packages created between 2026-12-02 09:21 UTC and 2026-12-02 10:19 UTC.

[Full CSV](data/new-nuget-packages-2026-12-02T10-19-23-413842Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-02 09:26:39 | [Mogenius.Sandboxes](https://www.nuget.org/packages/Mogenius.Sandboxes) | 0.2.0 | mogenius | C# SDK for mogenius sandboxes: lifecycle, commands, code runs, sessions, files… |
| 2026-12-02 09:43:28 | [Transitio.Office](https://www.nuget.org/packages/Transitio.Office) | 1.5.0 | Transitio | Dependency-free PDF, Word, and Excel document generation for .NET, built entire… |
| 2026-12-02 09:48:08 | [Ghahook](https://www.nuget.org/packages/Ghahook) | 0.4.0 | Ghahook | Expose selected Grasshopper plugin methods as local MCP tools. |
| 2026-12-02 10:00:01 | [TriasDev.Templify.Builder](https://www.nuget.org/packages/TriasDev.Templify.Builder) | 0.1.0 | TriasDev GmbH & Co. KG | Code-first template builder for TriasDev.Templify: describe Word (.docx) and Op… |
| 2026-12-02 10:00:01 | [TriasDev.Templify.Builder.Testing](https://www.nuget.org/packages/TriasDev.Templify.Builder.Testing) | 0.1.0 | TriasDev GmbH & Co. KG | Test kit for TriasDev.Templify.Builder: verify template definitions in your CI… |
| 2026-12-02 10:03:40 | [GN2.ActionBridge](https://www.nuget.org/packages/GN2.ActionBridge) | 0.1.0 | GN2Studio | .NET 의존성 주입을 사용해 요청을 핸들러에 전달하고 요청·응답 파이프라인을 구성하는 라이브러리입니다. |
| 2026-12-02 10:05:04 | [Istarnova](https://www.nuget.org/packages/Istarnova) | 1.2.3 | The Istarnova Contributors | A .NET utility library: extensions and helpers, incremental source generators (… |
| 2026-12-02 10:05:06 | [Istarnova.AspNetCore](https://www.nuget.org/packages/Istarnova.AspNetCore) | 1.2.3 | The Istarnova Contributors | ASP.NET Core hosting building blocks shared by the applications: service defaul… |
| 2026-12-02 10:05:08 | [Istarnova.Blazor](https://www.nuget.org/packages/Istarnova.Blazor) | 1.2.3 | The Istarnova Contributors | Blazor Server building blocks without a component library: observable state, pe… |
| 2026-12-02 10:05:10 | [Istarnova.Blazor.FluentUI](https://www.nuget.org/packages/Istarnova.Blazor.FluentUI) | 1.2.3 | The Istarnova Contributors | FluentUI Blazor 5 building blocks shared by the applications: localized grids,… |
| 2026-12-02 10:05:15 | [Istarnova.Export](https://www.nuget.org/packages/Istarnova.Export) | 1.2.3 | The Istarnova Contributors | Excel and CSV export for Istarnova: FileExporter over ClosedXML and CsvHelper,… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
