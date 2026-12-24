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

## Latest list — 2026-12-24 22:21 UTC

New packages created between 2026-12-24 21:20 UTC and 2026-12-24 22:21 UTC.

[Full CSV](data/new-nuget-packages-2026-12-24T22-21-59-894644Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-24 21:23:24 | [BMD.NovaCore.Templates](https://www.nuget.org/packages/BMD.NovaCore.Templates) | 0.3.0 | Muhammed Ali AK | NovaCore template: `dotnet new novacore` creates a .NET 10 modular-monolith Web… |
| 2026-12-24 21:30:19 | [AotValidation](https://www.nuget.org/packages/AotValidation) | 0.1.0 | AotValidation Contributors | 100% FluentValidation API-compatible validation library powered by Roslyn Incre… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
