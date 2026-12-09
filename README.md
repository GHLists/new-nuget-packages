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

## Latest list — 2026-12-09 19:20 UTC

New packages created between 2026-12-09 18:22 UTC and 2026-12-09 19:20 UTC.

[Full CSV](data/new-nuget-packages-2026-12-09T19-20-16-597362Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-09 18:24:25 | [ContentIntelligence.Umbraco](https://www.nuget.org/packages/ContentIntelligence.Umbraco) | 0.1.0 | Putte Arvfors | Matomo analytics inside the Umbraco backoffice: a site dashboard and an Insight… |
| 2026-12-09 18:54:33 | [EpicMorg.AtlassianUI.Avalonia](https://www.nuget.org/packages/EpicMorg.AtlassianUI.Avalonia) | 0.1.0 | EpicMorg | Atlassian UI (AUI) style theme for Avalonia: the look of Jira / Confluence / Bi… |
| 2026-12-09 18:55:30 | [Anarchy.Toolkit.Testing.Automation](https://www.nuget.org/packages/Anarchy.Toolkit.Testing.Automation) | 1.0.0 | Leandro Melão Medeiros | A reusable acceptance run for Anarchy Toolkit presets: bootstraps and scaffolds… |
| 2026-12-09 18:56:59 | [CheeseSolutions.Theme](https://www.nuget.org/packages/CheeseSolutions.Theme) | 0.8.0 | CheeseSolutions contributors | CheeseSolutions design tokens: the suite's neutral scale, app accents, status,… |
| 2026-12-09 18:57:07 | [Soenneker.Calendly.Blazor](https://www.nuget.org/packages/Soenneker.Calendly.Blazor) | 11.0.53 | Jake Soenneker | A Blazor interop library for Calendly scheduling widgets |
| 2026-12-09 19:03:08 | [Bevel.Feeds](https://www.nuget.org/packages/Bevel.Feeds) | 0.13.0 | Khalid Abuhakmeh | RSS 2.0, Atom and JSON Feed 1.1 for Bevel sites (preview). |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
