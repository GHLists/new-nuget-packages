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

## Latest list — 2026-12-27 01:19 UTC

New packages created between 2026-12-27 00:21 UTC and 2026-12-27 01:19 UTC.

[Full CSV](data/new-nuget-packages-2026-12-27T01-19-22-75694Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-27 00:21:33 | [Majorsilence.NativeStatic.AvaloniaNative.macOS](https://www.nuget.org/packages/Majorsilence.NativeStatic.AvaloniaNative.macOS) | 12.2.2.1 | Majorsilence | Static libAvaloniaNative for single-file NativeAOT publishing of Avalonia appli… |
| 2026-12-27 00:41:02 | [vPing](https://www.nuget.org/packages/vPing) | 1.0.0 | Vestigium | Package Description |
| 2026-12-27 00:48:43 | [D365KnowledgeBase.SignIn](https://www.nuget.org/packages/D365KnowledgeBase.SignIn) | 1.0.0 | D365KnowledgeBase.SignIn | What a desktop tool needs to know to sign in to a Dynamics 365 Finance and Oper… |
| 2026-12-27 00:58:22 | [Vakarchuk.XrmToolBox.ErdVisualizer](https://www.nuget.org/packages/Vakarchuk.XrmToolBox.ErdVisualizer) | 1.2026.12.1 | Oleg Vakarchuk | Draws entity relationship diagrams from live Dataverse metadata, with lines you… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
