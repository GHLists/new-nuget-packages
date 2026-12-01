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

## Latest list — 2026-12-01 00:21 UTC

New packages created between 2026-11-30 23:19 UTC and 2026-12-01 00:21 UTC.

[Full CSV](data/new-nuget-packages-2026-12-01T00-21-25-952916Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-11-30 23:21:35 | [Material.Design.3](https://www.nuget.org/packages/Material.Design.3) | 1.0.1 | Samse1337 | Complete Material Design 3 & Material 3 Expressive control library for Avalonia… |
| 2026-11-30 23:24:10 | [Webority.Pdf.Cli](https://www.nuget.org/packages/Webority.Pdf.Cli) | 0.23.0 | webority-pdf | Package Description |
| 2026-11-30 23:27:06 | [Webority.Pdf.Cli.linux-x64](https://www.nuget.org/packages/Webority.Pdf.Cli.linux-x64) | 0.23.0 | webority-pdf | Package Description |
| 2026-11-30 23:33:08 | [Webority.Social.Inbox.Ai](https://www.nuget.org/packages/Webority.Social.Inbox.Ai) | 0.36.0 | Webority Technologies | The AI drafter that judges which inbox items get a thank you or a saved link re… |
| 2026-12-01 00:02:19 | [Isotope](https://www.nuget.org/packages/Isotope) | 0.1.0 | Atypical Consulting | A small, AOT-friendly build automation library for C#: targets as code, failure… |
| 2026-12-01 00:02:20 | [Isotope.Mcp](https://www.nuget.org/packages/Isotope.Mcp) | 0.1.0 | Atypical Consulting | Serves an Isotope build's targets to agents over the Model Context Protocol (st… |
| 2026-12-01 00:09:12 | [Corfedo.Engine.Protocol](https://www.nuget.org/packages/Corfedo.Engine.Protocol) | 0.0.1 | Corfedo contributors | Internal infrastructure contracts between Corfedo Platform and Corfedo Search. |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
