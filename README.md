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

## Latest list — 2026-12-08 02:18 UTC

New packages created between 2026-12-08 01:21 UTC and 2026-12-08 02:18 UTC.

[Full CSV](data/new-nuget-packages-2026-12-08T02-18-46-903132Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-08 01:22:12 | [AdushevaLR5NuGet.Student4grade](https://www.nuget.org/packages/AdushevaLR5NuGet.Student4grade) | 1.0.0 | AdushevaEV | Package Description |
| 2026-12-08 01:23:25 | [Animal.Battles.Ranked](https://www.nuget.org/packages/Animal.Battles.Ranked) | 1.0.0 | Gary E. Kellstrom, III | Online ranked battles for Animal.Battles over the Animal relay: a matchmaking q… |
| 2026-12-08 01:44:03 | [Appsectarium.osx-x64](https://www.nuget.org/packages/Appsectarium.osx-x64) | 1.0.0 | dotnetarium | Scan source code and keep the evidence behind application security reviews. |
| 2026-12-08 01:50:50 | [Appsectarium.osx-arm64](https://www.nuget.org/packages/Appsectarium.osx-arm64) | 1.0.0 | dotnetarium | Scan source code and keep the evidence behind application security reviews. |
| 2026-12-08 01:57:27 | [Appsectarium](https://www.nuget.org/packages/Appsectarium) | 1.0.0 | dotnetarium | Scan source code and keep the evidence behind application security reviews. |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
