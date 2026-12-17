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

## Latest list — 2026-12-17 02:19 UTC

New packages created between 2026-12-17 01:19 UTC and 2026-12-17 02:19 UTC.

[Full CSV](data/new-nuget-packages-2026-12-17T02-19-10-050548Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-17 01:28:44 | [Floorplan.Templates](https://www.nuget.org/packages/Floorplan.Templates) | 0.2.0 | Brad Westness | dotnet new templates for Floorplan VerifiedMark (*.cs.v.md -> *.g.cs) libraries… |
| 2026-12-17 01:34:34 | [PolyhydraSoftware.Core.UDP](https://www.nuget.org/packages/PolyhydraSoftware.Core.UDP) | 1.0.0.30 | Polyhydra Games | UDP networking utilities for .NET applications |
| 2026-12-17 01:36:20 | [StellarAdmin.Mcp](https://www.nuget.org/packages/StellarAdmin.Mcp) | 0.115.0 | Jerrie Pelser | StellarAdmin Model Context Protocol (MCP) server exposing registered resources… |
| 2026-12-17 01:57:26 | [FluentMigrator_Coordinated](https://www.nuget.org/packages/FluentMigrator_Coordinated) | 8.1.26351.7 | aalex675 | Extends FluentMigrator to support coordination of database migrations (base + c… |
| 2026-12-17 01:57:47 | [Zespy.Ndis.SupportCatalogue.Client.Extensions](https://www.nuget.org/packages/Zespy.Ndis.SupportCatalogue.Client.Extensions) | 1.81.0 | Michael Randall | Registers the Zespy NDIS Support Catalogue client with Microsoft dependency inj… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
