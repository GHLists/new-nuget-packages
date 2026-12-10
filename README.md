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

## Latest list — 2026-12-10 03:19 UTC

New packages created between 2026-12-10 02:19 UTC and 2026-12-10 03:19 UTC.

[Full CSV](data/new-nuget-packages-2026-12-10T03-19-50-602341Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-10 02:20:09 | [MetaFrm.Security.SHA512.net11.0](https://www.nuget.org/packages/MetaFrm.Security.SHA512.net11.0) | 11.0.1 | dsun | Meta Framework (Multi platform & Meta management) |
| 2026-12-10 02:28:28 | [MetaFrm.Service.ClientApi.net11.0](https://www.nuget.org/packages/MetaFrm.Service.ClientApi.net11.0) | 11.0.1 | dsun | Meta Framework (Multi platform & Meta management) |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
