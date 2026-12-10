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

## Latest list — 2026-12-10 08:19 UTC

New packages created between 2026-12-10 07:21 UTC and 2026-12-10 08:19 UTC.

[Full CSV](data/new-nuget-packages-2026-12-10T08-19-11-023831Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-10 07:22:53 | [HyperCodecs.Imaging](https://www.nuget.org/packages/HyperCodecs.Imaging) | 3.0.0 | Glenn Watson and Contributors | Image manipulation for HyperCodecs: premultiplied frames, colour adjustments, c… |
| 2026-12-10 07:32:12 | [Webority.Imaging.AspNetCore](https://www.nuget.org/packages/Webority.Imaging.AspNetCore) | 0.185.0 | Webority Technologies | Turns an ASP.NET Core form upload into an optimised image through Webority.Imag… |
| 2026-12-10 07:41:45 | [Pluzhnik.AppLogger.Lab5.Test](https://www.nuget.org/packages/Pluzhnik.AppLogger.Lab5.Test) | 1.0.1 | Sofia Pluzhnik | Package Description |
| 2026-12-10 07:44:49 | [AgentBrief.Check](https://www.nuget.org/packages/AgentBrief.Check) | 0.1.0 | Ninja Builder Team | MSBuild targets that check an AI coding agent brief (AGENT-BRIEF.md) before the… |
| 2026-12-10 07:48:56 | [Umbraco.Analytics.UI](https://www.nuget.org/packages/Umbraco.Analytics.UI) | 19.0.0 | Umbraco | Shared backoffice charts, tables, KPI tiles and filters for Umbraco product ana… |
| 2026-12-10 07:53:21 | [Parlam.ContentHub.Optimizely](https://www.nuget.org/packages/Parlam.ContentHub.Optimizely) | 1.0.0 | Parlam | Add-on that opens the Parlam Content Hub translation app from Optimizely CMS 13… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
