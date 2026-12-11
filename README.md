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

## Latest list — 2026-12-11 19:19 UTC

New packages created between 2026-12-11 18:19 UTC and 2026-12-11 19:19 UTC.

[Full CSV](data/new-nuget-packages-2026-12-11T19-19-41-153973Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-11 18:21:49 | [RiktigRefactor.CSharp.Tool](https://www.nuget.org/packages/RiktigRefactor.CSharp.Tool) | 0.1.0 | RiktigRefactor.CSharp.Tool | Behavior-preserving C# refactorings. Refuses when it cannot prove a change is s… |
| 2026-12-11 18:34:03 | [DPMDEV.BaseLibGraph](https://www.nuget.org/packages/DPMDEV.BaseLibGraph) | 1.4.0 | Derek Papworth | Base library Microsoft Graph services |
| 2026-12-11 18:36:34 | [Our.Umbraco.ErrorDashboard.Automate](https://www.nuget.org/packages/Our.Umbraco.ErrorDashboard.Automate) | 19.0.0 | Steve Vaneeckhout | Adds an "Error spike detected" trigger to Umbraco Automate, so an automation ca… |
| 2026-12-11 18:38:02 | [Monolytics.Umbraco](https://www.nuget.org/packages/Monolytics.Umbraco) | 0.1.0 | Monolytics | See how visitors use your website and ask them why. Session replay and website… |
| 2026-12-11 18:54:10 | [YE.Web](https://www.nuget.org/packages/YE.Web) | 1.64.2 | Your Ecommerce UK | Your Ecommerce UK - web: storefront pages, admin area, base styles. |
| 2026-12-11 18:58:02 | [Bobcat.Ui](https://www.nuget.org/packages/Bobcat.Ui) | 1.3.7 | Jeremy D. Miller | The Bobcat run console as a library: the run board and the Event Model canvas,… |
| 2026-12-11 18:58:25 | [paccor.DirectorySbom](https://www.nuget.org/packages/paccor.DirectorySbom) | 0.5.0 | NSA Cybersecurity Directorate | Generates a CycloneDX SBOM that inventories every file in a directory with its… |
| 2026-12-11 18:59:11 | [paccor.DistSbom](https://www.nuget.org/packages/paccor.DistSbom) | 0.5.0 | NSA Cybersecurity Directorate | Generates and verifies signed CycloneDX SBOMs for release artifacts: each archi… |
| 2026-12-11 18:59:26 | [paccor.PluginSbom](https://www.nuget.org/packages/paccor.PluginSbom) | 0.5.0 | NSA Cybersecurity Directorate | Generates the CycloneDX SBOM for a paccor hardware manifest plugin bundle and v… |
| 2026-12-11 19:12:14 | [Rmp.MotorDriveEfficiency.Abstractions](https://www.nuget.org/packages/Rmp.MotorDriveEfficiency.Abstractions) | 1.0.0 | Rubicon Microproducts | Public contracts, models, interfaces, and enumerations for RMP motor-drive effi… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
