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

## Latest list — 2026-12-05 01:20 UTC

New packages created between 2026-12-05 00:19 UTC and 2026-12-05 01:20 UTC.

[Full CSV](data/new-nuget-packages-2026-12-05T01-20-41-46241Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-05 00:44:17 | [HBA.NeuroEvolution](https://www.nuget.org/packages/HBA.NeuroEvolution) | 1.1.0 | HbaTech | Neuroevolución para .NET: evoluciona los pesos y sesgos de redes Hba.NeuralNet… |
| 2026-12-05 00:54:51 | [Novolis.Security.WordLists](https://www.nuget.org/packages/Novolis.Security.WordLists) | 2027.0.1.70 | Novolis | Word lists used to build passphrases and secrets. |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
