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

## Latest list — 2026-12-24 20:22 UTC

New packages created between 2026-12-24 19:20 UTC and 2026-12-24 20:22 UTC.

[Full CSV](data/new-nuget-packages-2026-12-24T20-22-36-112119Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-24 19:20:59 | [GSoulavy.RuleEngine.Json](https://www.nuget.org/packages/GSoulavy.RuleEngine.Json) | 3.5.0 | Gab Soulavy | Configure, serialize and safely reload JSON rule sets for GSoulavy.RuleEngine. |
| 2026-12-24 19:43:42 | [Apos.Tablet](https://www.nuget.org/packages/Apos.Tablet) | 0.1.0 | Jean-David Moisan | Pen tablet input for .NET: pressure, tilt, and eraser on Windows, Linux, macOS,… |
| 2026-12-24 20:04:44 | [BooBoot.Client](https://www.nuget.org/packages/BooBoot.Client) | 0.9.14 | sonatique | Client for BooBoot: power, SD card and serial console of a device under test, o… |
| 2026-12-24 20:05:23 | [GSoulavy.RuleEngine.DependencyInjection](https://www.nuget.org/packages/GSoulavy.RuleEngine.DependencyInjection) | 3.5.0 | Gab Soulavy | Register GSoulavy.RuleEngine kernels and typed rule sets with Microsoft.Extensi… |
| 2026-12-24 20:05:24 | [GSoulavy.RuleEngine.AspNetCore](https://www.nuget.org/packages/GSoulavy.RuleEngine.AspNetCore) | 3.5.0 | Gab Soulavy | Validate ASP.NET Core Minimal API requests with GSoulavy.RuleEngine. |
| 2026-12-24 20:07:53 | [GoNet.Modules.Helm.Registry](https://www.nuget.org/packages/GoNet.Modules.Helm.Registry) | 3.19.0 | Roman Lytvyn | Helm chart downloads for .NET: HTTP getters, OCI registry access and dependency… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
