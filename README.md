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

## Latest list — 2026-12-16 03:20 UTC

New packages created between 2026-12-16 02:20 UTC and 2026-12-16 03:20 UTC.

[Full CSV](data/new-nuget-packages-2026-12-16T03-20-16-103387Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-16 02:29:37 | [GenHTTP.Lambda.Capabilities](https://www.nuget.org/packages/GenHTTP.Lambda.Capabilities) | 0.17.0 | Andreas Nägeli | The contracts the code of a GenHTTP Lambda compiles against: workspace, resourc… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
