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

## Latest list — 2026-12-20 01:20 UTC

New packages created between 2026-12-20 00:20 UTC and 2026-12-20 01:20 UTC.

[Full CSV](data/new-nuget-packages-2026-12-20T01-20-28-665923Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-20 00:21:01 | [SMAWKSharp](https://www.nuget.org/packages/SMAWKSharp) | 0.1.0 | Jeffeek | SMAWK row-minima search for totally monotone matrices in O(rows + cols). Depend… |
| 2026-12-20 00:28:26 | [Evariops.Formats.SimdJson.AspNetCore](https://www.nuget.org/packages/Evariops.Formats.SimdJson.AspNetCore) | 0.2.0 | Evariops | ASP.NET Core with Evariops.Formats.SimdJson: request bodies bound and responses… |
| 2026-12-20 01:11:43 | [JakePerry.UniSandbox](https://www.nuget.org/packages/JakePerry.UniSandbox) | 0.1.0 | Jake Perry | Checks that Unity packages compile in every Unity editor version they support. |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
