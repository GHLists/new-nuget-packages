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

## Latest list — 2026-12-01 13:19 UTC

New packages created between 2026-12-01 12:20 UTC and 2026-12-01 13:19 UTC.

[Full CSV](data/new-nuget-packages-2026-12-01T13-19-18-193211Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-01 12:26:13 | [Netnr.DuckDB](https://www.nuget.org/packages/Netnr.DuckDB) | 1.5.6 | netnr | 基于 DuckDB.NET 1.5.6.1 源码合并的单一类库，命名空间保持原样（DuckDB.NET.Native / DuckDB.NET.Data）。… |
| 2026-12-01 12:33:33 | [OmniCore.Workflows](https://www.nuget.org/packages/OmniCore.Workflows) | 1.11.0 | OmniCore | Build custom OmniCore workflow nodes: mark a method with [WorkflowNode]; its pa… |
| 2026-12-01 12:33:36 | [JazzCash.Sdk](https://www.nuget.org/packages/JazzCash.Sdk) | 1.0.0 | Muhammad Sajjad | .NET Client SDK for the JazzCash Payment Gateway REST & Portal APIs with automa… |
| 2026-12-01 12:35:15 | [Brutor.AgentAuth](https://www.nuget.org/packages/Brutor.AgentAuth) | 0.2.0 | Brutor AI Ltd | Workload identity for agents calling Brutor Agent Control: a short-lived token… |
| 2026-12-01 12:35:16 | [Brutor.AgentAuth.Aws](https://www.nuget.org/packages/Brutor.AgentAuth.Aws) | 0.2.0 | Brutor AI Ltd | AWS IAM for Brutor.AgentAuth: the aws source, a SigV4-signed sts:GetCallerIdent… |
| 2026-12-01 12:35:17 | [Brutor.AgentAuth.Spiffe](https://www.nuget.org/packages/Brutor.AgentAuth.Spiffe) | 0.2.0 | Brutor AI Ltd | The SPIFFE Workload API for Brutor.AgentAuth: the spiffe source (a JWT-SVID) an… |
| 2026-12-01 12:45:26 | [TervForge.HtmlRenderer.Skia](https://www.nuget.org/packages/TervForge.HtmlRenderer.Skia) | 0.11.2 | TervForge | Standalone HTML and CSS rasterization with SkiaSharp, including PNG output, SVG… |
| 2026-12-01 12:47:38 | [DCoding.Xml.Providers.Http](https://www.nuget.org/packages/DCoding.Xml.Providers.Http) | 1.2.0 | d-coding | Explicit HTTP origin registration for DCoding.Xml resources. |
| 2026-12-01 12:50:16 | [DCoding.Xml.XQuery.RestXq](https://www.nuget.org/packages/DCoding.Xml.XQuery.RestXq) | 1.2.0 | d-coding | Optional host adapter for selected EXQuery RESTXQ 1.0 draft annotations. |
| 2026-12-01 12:55:46 | [SmartSoftware.Application](https://www.nuget.org/packages/SmartSoftware.Application) | 3.0.16 | SmartSoftware.Application | SmartSoftware.Application |
| 2026-12-01 12:55:48 | [SmartSoftware.Application.Contracts](https://www.nuget.org/packages/SmartSoftware.Application.Contracts) | 3.0.16 | SmartSoftware.Application.Con… | SmartSoftware.Application.Contracts |
| 2026-12-01 12:55:51 | [SmartSoftware.Blazor.Ui](https://www.nuget.org/packages/SmartSoftware.Blazor.Ui) | 3.0.16 | SmartSoftware.Blazor.Ui | SmartSoftware.Blazor.Ui |
| 2026-12-01 12:55:54 | [SmartSoftware.Domain](https://www.nuget.org/packages/SmartSoftware.Domain) | 3.0.16 | SmartSoftware.Domain | SmartSoftware.Domain |
| 2026-12-01 12:55:57 | [SmartSoftware.Domain.Shared](https://www.nuget.org/packages/SmartSoftware.Domain.Shared) | 3.0.16 | SmartSoftware.Domain.Shared | SmartSoftware.Domain.Shared |
| 2026-12-01 12:56:00 | [SmartSoftware.EntityFrameworkCore](https://www.nuget.org/packages/SmartSoftware.EntityFrameworkCore) | 3.0.16 | SmartSoftware.EntityFramework… | SmartSoftware.EntityFrameworkCore |
| 2026-12-01 12:56:03 | [SmartSoftware.HttpApi](https://www.nuget.org/packages/SmartSoftware.HttpApi) | 3.0.16 | SmartSoftware.HttpApi | SmartSoftware.HttpApi |
| 2026-12-01 12:56:06 | [SmartSoftware.HttpApi.Client](https://www.nuget.org/packages/SmartSoftware.HttpApi.Client) | 3.0.16 | SmartSoftware.HttpApi.Client | SmartSoftware.HttpApi.Client |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
