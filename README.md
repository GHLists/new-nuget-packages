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

## Latest list — 2026-12-23 04:20 UTC

New packages created between 2026-12-23 03:21 UTC and 2026-12-23 04:20 UTC.

[Full CSV](data/new-nuget-packages-2026-12-23T04-20-02-064029Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-23 03:25:45 | [Fdw.Services.Apps](https://www.nuget.org/packages/Fdw.Services.Apps) | 1.10.0 | Fdw Team | Applications kept as configuration: each one an assembly of the platform's serv… |
| 2026-12-23 03:25:46 | [Fdw.Services.Apps.Endpoints](https://www.nuget.org/packages/Fdw.Services.Apps.Endpoints) | 1.10.0 | Fdw Team | The HTTP routes of the app domain: list, read, create, change and delete an app… |
| 2026-12-23 03:26:28 | [Fdw.Services.DataTests](https://www.nuget.org/packages/Fdw.Services.DataTests) | 1.10.0 | Fdw Team | Data test suites kept as configuration, with the cases made from their Gherkin… |
| 2026-12-23 03:26:30 | [Fdw.Services.DataTests.Clients](https://www.nuget.org/packages/Fdw.Services.DataTests.Clients) | 1.10.0 | Fdw Team | Development tools and utilities for the Fdw ecosystem. |
| 2026-12-23 03:26:31 | [Fdw.Services.DataTests.Clients.Models](https://www.nuget.org/packages/Fdw.Services.DataTests.Clients.Models) | 1.10.0 | Fdw Team | Development tools and utilities for the Fdw ecosystem. |
| 2026-12-23 03:26:32 | [Fdw.Services.DataTests.Endpoints](https://www.nuget.org/packages/Fdw.Services.DataTests.Endpoints) | 1.10.0 | Fdw Team | Development tools and utilities for the Fdw ecosystem. |
| 2026-12-23 03:28:21 | [Fdw.Testing.DataTests](https://www.nuget.org/packages/Fdw.Testing.DataTests) | 1.10.0 | Fdw Team | Data tests (FDW-9688): the step executors that run the typed steps of Fdw.Testi… |
| 2026-12-23 03:28:22 | [Fdw.Testing.DataTests.Abstractions](https://www.nuget.org/packages/Fdw.Testing.DataTests.Abstractions) | 1.10.0 | Fdw Team | Data tests (FDW-9686): the keyword, role, parameter and comparison TypeCollecti… |
| 2026-12-23 03:28:23 | [Fdw.Testing.DataTests.Xunit](https://www.nuget.org/packages/Fdw.Testing.DataTests.Xunit) | 1.10.0 | Fdw Team | Data tests (FDW-9694): a test project references this package and lists .featur… |
| 2026-12-23 03:28:25 | [Fdw.Testing.Results](https://www.nuget.org/packages/Fdw.Testing.Results) | 1.10.0 | Fdw Team | Development tools and utilities for the Fdw ecosystem. |
| 2026-12-23 03:28:26 | [Fdw.Testing.Results.Abstractions](https://www.nuget.org/packages/Fdw.Testing.Results.Abstractions) | 1.10.0 | Fdw Team | Development tools and utilities for the Fdw ecosystem. |
| 2026-12-23 03:33:44 | [ApiShape.EntityFrameworkCore](https://www.nuget.org/packages/ApiShape.EntityFrameworkCore) | 2.1.0 | lttruc1402 | EF Core integration for ApiShape: turns a field expression such as "id,customer… |
| 2026-12-23 03:40:04 | [Ram7Ex](https://www.nuget.org/packages/Ram7Ex) | 1.0.0 | Me | This is a test nupkg. |
| 2026-12-23 03:41:23 | [EdgePDF.Viewer.AspNet.Embed](https://www.nuget.org/packages/EdgePDF.Viewer.AspNet.Embed) | 12.6.0 | RasterEdge | RasterEdge EdgePDF ASP.NET Embed PDF Viewer: Embed, view, comment PDF viewer in… |
| 2026-12-23 03:47:06 | [MorphStage.Client](https://www.nuget.org/packages/MorphStage.Client) | 1.0.0 | MorphStage | Lightweight .NET helper for building MorphStage AI photo-to-video template URLs. |
| 2026-12-23 03:55:26 | [SharpDeps.any](https://www.nuget.org/packages/SharpDeps.any) | 2.0.0 | SharpDeps.Cli | Local C# code search and dependency analysis for AI coding agents. Use the Shar… |
| 2026-12-23 03:55:28 | [SharpDeps.linux-musl-x64](https://www.nuget.org/packages/SharpDeps.linux-musl-x64) | 2.0.0 | SharpDeps.Cli | Local C# code search and dependency analysis for AI coding agents. Use the Shar… |
| 2026-12-23 03:55:30 | [SharpDeps.linux-x64](https://www.nuget.org/packages/SharpDeps.linux-x64) | 2.0.0 | SharpDeps.Cli | Local C# code search and dependency analysis for AI coding agents. Use the Shar… |
| 2026-12-23 03:55:31 | [SharpDeps.win-x64](https://www.nuget.org/packages/SharpDeps.win-x64) | 2.0.0 | SharpDeps.Cli | Local C# code search and dependency analysis for AI coding agents. Use the Shar… |
| 2026-12-23 04:00:21 | [Zhmdff.Auth.Infrastructure.Design](https://www.nuget.org/packages/Zhmdff.Auth.Infrastructure.Design) | 5.0.0 | Mahmud Ahmadov | Design-time `dotnet ef` tooling factory for AuthPackage (BaseAuthDbContextFacto… |
| 2026-12-23 04:00:25 | [xmldocdowner](https://www.nuget.org/packages/xmldocdowner) | 0.4.0.7 | Pxtl | Converts Visual Studio XML documentation files to GitHub-flavored Markdown, as… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
