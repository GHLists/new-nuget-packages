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

## Latest list — 2026-12-13 05:19 UTC

New packages created between 2026-12-13 04:21 UTC and 2026-12-13 05:19 UTC.

[Full CSV](data/new-nuget-packages-2026-12-13T05-19-53-098989Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-13 04:29:37 | [ExGrid.Mcp](https://www.nuget.org/packages/ExGrid.Mcp) | 0.4.0 | AkiraMisawa | The documentation of the ExGrid family for a coding agent: a Model Context Prot… |
| 2026-12-13 04:29:40 | [ExGrid.Templates](https://www.nuget.org/packages/ExGrid.Templates) | 0.4.0 | AkiraMisawa | dotnet new exgrid: a Blazor Web App with an ExGrid on its first page, under the… |
| 2026-12-13 04:53:57 | [NCode.Jose.Discovery.Abstractions](https://www.nuget.org/packages/NCode.Jose.Discovery.Abstractions) | 0.13.0 | NCode Group | Contracts of remote JSON Web Key Sets for NCode.Jose: the key set source, its o… |
| 2026-12-13 04:53:59 | [NCode.Jose.Discovery](https://www.nuget.org/packages/NCode.Jose.Discovery) | 0.13.0 | NCode Group | Remote JSON Web Key Sets for NCode.Jose: fetches a jwks_uri over HTTPS through… |
| 2026-12-13 04:54:57 | [Finatic.Server](https://www.nuget.org/packages/Finatic.Server) | 0.1.0 | Finatic | Finatic server SDK for .NET: sessions, Connect portal URLs, account data and or… |
| 2026-12-13 05:07:36 | [SharpAstro.TianWen.DAL](https://www.nuget.org/packages/SharpAstro.TianWen.DAL) | 5.0.571 | TianWen.DAL | Defines a vendor-neutral access layer for consumer astronomical devices like ZW… |
| 2026-12-13 05:10:41 | [MetaFrm.Razor.Home.net11.0](https://www.nuget.org/packages/MetaFrm.Razor.Home.net11.0) | 11.0.1 | dsun | Meta Framework (Multi platform & Meta management) |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
