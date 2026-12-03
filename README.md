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

## Latest list — 2026-12-03 12:22 UTC

New packages created between 2026-12-03 11:19 UTC and 2026-12-03 12:22 UTC.

[Full CSV](data/new-nuget-packages-2026-12-03T12-22-42-238303Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-03 11:19:54 | [Abstractions.AgentSkills.Targets](https://www.nuget.org/packages/Abstractions.AgentSkills.Targets) | 1.0.1 | Abstractions AS | The build targets that copy the agent skills of the packages a project uses (as… |
| 2026-12-03 11:20:10 | [SnesCS.Templates](https://www.nuget.org/packages/SnesCS.Templates) | 0.2.4 | Animapix | Modèle de jeu Super NES en C# pour dotnet new snes. |
| 2026-12-03 11:38:28 | [Nullean.Snapshots.Relevance](https://www.nuget.org/packages/Nullean.Snapshots.Relevance) | 0.21.0 | Nullean and contributors | Search-relevance snapshots for Nullean.Snapshots, on judy: run a judgement set… |
| 2026-12-03 11:38:58 | [FairDice](https://www.nuget.org/packages/FairDice) | 1.1.0 | fairdice.ir | Provably fair, seed-based dice, cards and lottery draws for game servers and Un… |
| 2026-12-03 11:52:36 | [Defra.Livestock.Sdk.Strategies](https://www.nuget.org/packages/Defra.Livestock.Sdk.Strategies) | 0.3.0 | Defra | Implementation of the Livestock Information Service (LIS) strategies package: f… |
| 2026-12-03 11:55:37 | [Sabk.Css](https://www.nuget.org/packages/Sabk.Css) | 1.0.0 | Hedayat Kamalian | Build CSS from C# with a strongly-typed, fluent object model and render it to t… |
| 2026-12-03 11:56:39 | [OpenApiGui.Utd](https://www.nuget.org/packages/OpenApiGui.Utd) | 0.1.0 | openApiGui | Thème UTD (gouvernement du Québec) pour OpenApiGui : palette, Open Sans et PIV… |
| 2026-12-03 11:57:00 | [OpenApiGui](https://www.nuget.org/packages/OpenApiGui) | 0.1.0 | openApiGui | Client OpenAPI embarquable pour ASP.NET Core : formulaires guidés par le schéma… |
| 2026-12-03 11:58:57 | [Axodox.Common.Static-vc143](https://www.nuget.org/packages/Axodox.Common.Static-vc143) | 1.0.134 | Peter Major | Axodox.Common is an open source framework of reusable C++ components, with an a… |
| 2026-12-03 12:01:59 | [Axodox.Common.Static-vc143.Symbols](https://www.nuget.org/packages/Axodox.Common.Static-vc143.Symbols) | 1.0.134 | Peter Major | Debug symbols (PDBs) of the Axodox.Common.Static-vc143 static libraries. Add it… |
| 2026-12-03 12:03:32 | [ContentInventory.Report.Umbraco](https://www.nuget.org/packages/ContentInventory.Report.Umbraco) | 1.0.0 | Alaeddin Alhamoud | Adds a read-only Content section dashboard for auditing Umbraco pages and publi… |
| 2026-12-03 12:04:28 | [AuthIMO.Server](https://www.nuget.org/packages/AuthIMO.Server) | 0.1.0 | Evotec | Host-neutral sign-in and authorization for services: API keys, local accounts,… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
