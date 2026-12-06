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

## Latest list — 2026-12-06 20:19 UTC

New packages created between 2026-12-06 19:20 UTC and 2026-12-06 20:19 UTC.

[Full CSV](data/new-nuget-packages-2026-12-06T20-19-54-435129Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-06 19:31:23 | [JMI.DotNet11.REST.API.DB.Aspire.Template.CSharp](https://www.nuget.org/packages/JMI.DotNet11.REST.API.DB.Aspire.Template.CSharp) | 11.0.2862 | Jon Mikel Inza | Accelerate the creation of .NET 11 REST API projects (business oriented, includ… |
| 2026-12-06 19:34:59 | [Arch.Extended.Inspector](https://www.nuget.org/packages/Arch.Extended.Inspector) | 3.0.0 | genaray | World analysis, memory diagnostics, tracing and metrics for Arch ECS. |
| 2026-12-06 19:38:27 | [Arch.Extended.Inspector.Systems](https://www.nuget.org/packages/Arch.Extended.Inspector.Systems) | 3.0.0 | genaray | System profiling, performance budgets and inspector sessions for Arch ECS. |
| 2026-12-06 19:41:13 | [Arch.Extended.Inspector.Web](https://www.nuget.org/packages/Arch.Extended.Inspector.Web) | 3.0.0 | genaray | An embedded web dashboard for the Arch ECS inspector. |
| 2026-12-06 19:44:07 | [Gathlan.Sdk](https://www.nuget.org/packages/Gathlan.Sdk) | 0.1.0 | Gathlan | Server-side .NET client for Gathlan's execution API. |
| 2026-12-06 19:52:09 | [Phydelta.Ph4Blazor.Integrations.Diagrams](https://www.nuget.org/packages/Phydelta.Ph4Blazor.Integrations.Diagrams) | 1.1.0 | Phydelta LTD | Optional Ph4Blazor integration with Mermaid: MermaidDiagram component that rend… |
| 2026-12-06 19:52:42 | [FetMel.ComplexMathLib](https://www.nuget.org/packages/FetMel.ComplexMathLib) | 1.0.0 | Timur Fetullaev | Library for complex number operations |
| 2026-12-06 19:58:03 | [RA.Utilities.Yarp.Entities](https://www.nuget.org/packages/RA.Utilities.Yarp.Entities) | 10.0.0 | Redon Alla | Provides a strongly typed Entity Framework Core model for storing YARP (Yet Ano… |
| 2026-12-06 20:04:54 | [Soenneker.Html.Sanitizer](https://www.nuget.org/packages/Soenneker.Html.Sanitizer) | 11.0.1 | Jake Soenneker | Allowlist-based HTML sanitization for authored content. |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
