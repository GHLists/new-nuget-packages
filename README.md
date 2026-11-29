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

## Latest list — 2026-11-29 08:19 UTC

New packages created between 2026-11-29 07:19 UTC and 2026-11-29 08:19 UTC.

[Full CSV](data/new-nuget-packages-2026-11-29T08-19-13-347242Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-11-29 07:23:59 | [AnointedAutomation.Voice](https://www.nuget.org/packages/AnointedAutomation.Voice) | 0.1.0 | Anointed Automation Corporati… | Open source voice relay: TLS over TCP, token authenticated rooms, server-driven… |
| 2026-11-29 07:25:19 | [OneGTMLab.PlanBreakEven](https://www.nuget.org/packages/OneGTMLab.PlanBreakEven) | 1.0.0 | OneGTMLab | Monthly cost of several plans at different seat counts from your own price figu… |
| 2026-11-29 07:25:21 | [OneGTMLab.OverageCost](https://www.nuget.org/packages/OneGTMLab.OverageCost) | 1.0.0 | OneGTMLab | Overage cost per tool from your own plan figures: units above the included amou… |
| 2026-11-29 07:44:13 | [Okisioli.Teacups.Core](https://www.nuget.org/packages/Okisioli.Teacups.Core) | 0.1.0 | Okisioli.Teacups.Core | Platform-neutral helpers shared across .NET applications. |
| 2026-11-29 07:44:16 | [Okisioli.Teacups.Sharing](https://www.nuget.org/packages/Okisioli.Teacups.Sharing) | 0.2.0 | Okisioli.Teacups.Sharing | Generate short public IDs and readable random codes. |
| 2026-11-29 07:51:53 | [Quick.Redis](https://www.nuget.org/packages/Quick.Redis) | 10.2.4 | YANGLI | High-performance, AOT-friendly Redis connection client with standalone, sentine… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
