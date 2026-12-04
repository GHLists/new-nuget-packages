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

## Latest list — 2026-12-04 11:21 UTC

New packages created between 2026-12-04 10:21 UTC and 2026-12-04 11:21 UTC.

[Full CSV](data/new-nuget-packages-2026-12-04T11-21-48-519122Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-04 10:22:50 | [Isssony.HotelPricing](https://www.nuget.org/packages/Isssony.HotelPricing) | 1.0.0 | isssony | Hotel accommodation cost calculation library. |
| 2026-12-04 10:24:01 | [PrcxiOS.Protocol.ZMotionSDK](https://www.nuget.org/packages/PrcxiOS.Protocol.ZMotionSDK) | 1.0.0 | Lejoy | Package Description |
| 2026-12-04 10:24:06 | [Epsilon.DataScopes.Core](https://www.nuget.org/packages/Epsilon.DataScopes.Core) | 0.2.1 | Kasra Shamsaei | Epsilon DataScopes.Core: closure tree, membership, kinds, access, inheritable R… |
| 2026-12-04 10:24:12 | [Epsilon.DataScopes.OrganizationUnits](https://www.nuget.org/packages/Epsilon.DataScopes.OrganizationUnits) | 0.2.1 | Kasra Shamsaei | Epsilon DataScopes OrganizationUnits strategy: single-table OrganizationUnit tr… |
| 2026-12-04 10:24:18 | [Epsilon.DataScopes.Owned](https://www.nuget.org/packages/Epsilon.DataScopes.Owned) | 0.2.1 | Kasra Shamsaei | Epsilon DataScopes Owned strategy: IDataScopeOwner composition with SaveChanges… |
| 2026-12-04 10:24:24 | [Epsilon.DataScopes.Provider](https://www.nuget.org/packages/Epsilon.DataScopes.Provider) | 0.2.1 | Kasra Shamsaei | Epsilon DataScopes Provider strategy: host-owned hierarchy via IDataScopeHierar… |
| 2026-12-04 10:24:29 | [Epsilon.DataScopes.Tpt](https://www.nuget.org/packages/Epsilon.DataScopes.Tpt) | 0.2.1 | Kasra Shamsaei | Epsilon DataScopes TPT strategy: ScopeDefEntity with EF Core table-per-type map… |
| 2026-12-04 10:29:36 | [Bootstrap.WinForms](https://www.nuget.org/packages/Bootstrap.WinForms) | 1.0.0 | Bootstrap.WinForms Contributo… | Modern Bootstrap-styled UI control library for .NET Windows Forms applications,… |
| 2026-12-04 10:31:24 | [CyberSeal.SecurityBaseline](https://www.nuget.org/packages/CyberSeal.SecurityBaseline) | 1.0.0 | Cyber Seal | Small source-only helper for .NET apps: checks password strength and lists reco… |
| 2026-12-04 10:33:37 | [PowerForge.ModuleLoader](https://www.nuget.org/packages/PowerForge.ModuleLoader) | 3.0.199 | Przemyslaw Klys | Copies the PowerForge module loader into a module project's bin folder on build… |
| 2026-12-04 10:36:24 | [SelectView.FSharp.JsonSchemaCodeGen](https://www.nuget.org/packages/SelectView.FSharp.JsonSchemaCodeGen) | 0.1.0 | SelectView | Generate typed F# records and validating System.Text.Json parsers from JSON Sch… |
| 2026-12-04 10:50:45 | [Blazix.Charts](https://www.nuget.org/packages/Blazix.Charts) | 0.6.0 | Halden Collier | Composable SVG charts for Blazor, ported from recharts: area, bar, line, pie, r… |
| 2026-12-04 10:57:16 | [ND.FW.Observability.Core](https://www.nuget.org/packages/ND.FW.Observability.Core) | 2.0.0 | Novacis Digital | Observability helpers built on top of ND.FW.Observability. Multi-targets net8.0… |
| 2026-12-04 11:01:15 | [Kelivela.Open](https://www.nuget.org/packages/Kelivela.Open) | 0.1.0 | AxisVela | Client SDK for the KELIVELA sandbox protocol |
| 2026-12-04 11:10:47 | [Praxo.Core.Kelivela](https://www.nuget.org/packages/Praxo.Core.Kelivela) | 0.1.0 | AxisVela | Optional KELIVELA sandbox tools for PRAXO-CORE |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
