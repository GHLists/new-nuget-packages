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

## Latest list — 2026-12-22 19:22 UTC

New packages created between 2026-12-22 18:21 UTC and 2026-12-22 19:22 UTC.

[Full CSV](data/new-nuget-packages-2026-12-22T19-22-51-896434Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-22 18:22:01 | [DailyMesh.Templates](https://www.nuget.org/packages/DailyMesh.Templates) | 1.0.0 | Pavel Kravchenko | Configurable .NET 10 microservice template with Vertical Slice Architecture, Fa… |
| 2026-12-22 18:25:11 | [Supprocom.UnnecessaryGuardGuard](https://www.nuget.org/packages/Supprocom.UnnecessaryGuardGuard) | 0.1.0 | Supprocom | Commercial or AGPL-3.0. A Roslyn analyzer for C# that reports checks that never… |
| 2026-12-22 18:25:15 | [Supprocom.UnnecessaryGuardGuard.Tool](https://www.nuget.org/packages/Supprocom.UnnecessaryGuardGuard.Tool) | 0.1.0 | Supprocom | Commercial or AGPL-3.0. The ugg command: builds a solution with UnnecessaryGuar… |
| 2026-12-22 18:29:05 | [TYoshimura.DoubleDouble.ComplexIntegrate](https://www.nuget.org/packages/TYoshimura.DoubleDouble.ComplexIntegrate) | 1.0.0 | T.Yoshimura | Double-double complex contour integration using Gauss–Kronrod quadrature. |
| 2026-12-22 18:29:40 | [Shiny.Aspire.Hosting.Tunnel](https://www.nuget.org/packages/Shiny.Aspire.Hosting.Tunnel) | 2.0.0 | aritchie,ShinyLib | Public addresses for Aspire resources. A pluggable tunnel resource with the Shi… |
| 2026-12-22 18:29:40 | [Shiny.Aspire.Hosting.Gluetun](https://www.nuget.org/packages/Shiny.Aspire.Hosting.Gluetun) | 2.0.0 | aritchie,ShinyLib | Package Description |
| 2026-12-22 18:29:41 | [Shiny.Aspire.Hosting.Tunnel.AzureRelay](https://www.nuget.org/packages/Shiny.Aspire.Hosting.Tunnel.AzureRelay) | 2.0.0 | aritchie,ShinyLib | Azure Relay Hybrid Connections tunnelling for Aspire. Gives a project or contai… |
| 2026-12-22 18:29:44 | [Shiny.Aspire.Hosting.Tunnel.Ssh](https://www.nuget.org/packages/Shiny.Aspire.Hosting.Tunnel.Ssh) | 2.0.0 | aritchie,ShinyLib | SSH tunnelling for Aspire. Publishes a project or container endpoint through an… |
| 2026-12-22 18:36:27 | [ofprt](https://www.nuget.org/packages/ofprt) | 1.0.0 | magamed123 | OFPRT reference text files for .NET projects. |
| 2026-12-22 18:40:37 | [Helio.Core](https://www.nuget.org/packages/Helio.Core) | 0.1.0 | txrbo_raccoon | Lightweight, NativeAOT-compatible UI library for .NET built on SDL2. Reference… |
| 2026-12-22 18:40:57 | [Helio.Diagnostics](https://www.nuget.org/packages/Helio.Diagnostics) | 0.1.0 | txrbo_raccoon | Debug tools for Helio: a live control tree and property inspector window, opene… |
| 2026-12-22 18:41:08 | [Helio.Rendering](https://www.nuget.org/packages/Helio.Rendering) | 0.1.0 | txrbo_raccoon | SDL2 rendering backend for Helio: native windows, render actions and SDL2_ttf t… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
