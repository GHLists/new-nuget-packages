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

## Latest list — 2026-12-21 04:20 UTC

New packages created between 2026-12-21 03:44 UTC and 2026-12-21 04:20 UTC.

[Full CSV](data/new-nuget-packages-2026-12-21T04-20-18-738668Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-21 04:01:12 | [ZkUtils](https://www.nuget.org/packages/ZkUtils) | 0.1.0-alpha | Stefan Kewatt | ZkUtils is a small .NET utility library for everyday C# collection and validati… |
| 2026-12-21 04:07:52 | [AspNetConventions.Mvc.NewtonsoftJson](https://www.nuget.org/packages/AspNetConventions.Mvc.NewtonsoftJson) | 1.0.0 | keizrivas | Newtonsoft.Json (Json.NET) adapter for AspNetConventions. |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
