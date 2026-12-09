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

## Latest list — 2026-12-09 05:19 UTC

New packages created between 2026-12-09 04:21 UTC and 2026-12-09 05:19 UTC.

[Full CSV](data/new-nuget-packages-2026-12-09T05-19-48-122049Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-09 04:31:18 | [Joy.Pan.Baidu](https://www.nuget.org/packages/Joy.Pan.Baidu) | 0.0.1 | fuy.cbt | Package Description |
| 2026-12-09 04:46:57 | [Core.AspNet](https://www.nuget.org/packages/Core.AspNet) | 6.12.9 | XXXSS | Core.AspNet 通讯类库 |
| 2026-12-09 04:47:29 | [Joy.Json.SystemText](https://www.nuget.org/packages/Joy.Json.SystemText) | 0.0.1 | fuy.cbt | Json Converters, Extensions |
| 2026-12-09 05:07:30 | [Mediagene.AmazonCreatorsApi](https://www.nuget.org/packages/Mediagene.AmazonCreatorsApi) | 0.1.0 | Mediagene | Amazon Creators API client for .NET, ported from the official Node.js SDK. |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
