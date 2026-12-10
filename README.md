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

## Latest list — 2026-12-10 16:20 UTC

New packages created between 2026-12-10 15:19 UTC and 2026-12-10 16:20 UTC.

[Full CSV](data/new-nuget-packages-2026-12-10T16-20-59-984379Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-10 15:20:27 | [NHN.StatistikkAPI.Clients](https://www.nuget.org/packages/NHN.StatistikkAPI.Clients) | 0.2.0 | Team Statistikk | Client library for the Statistikk API with EntraID authentication. |
| 2026-12-10 15:21:35 | [LitoPDF.FontSubset.Glue](https://www.nuget.org/packages/LitoPDF.FontSubset.Glue) | 2026.12.0 | Intelis,FossPDF and QuestPDF… | Turns on font subsetting in LitoPDF with one line. |
| 2026-12-10 15:21:36 | [LitoPDF](https://www.nuget.org/packages/LitoPDF) | 2026.12.0 | Intelis,FossPDF and QuestPDF… | PDF generation library with a C# fluent API. Developed by Intelis from FossPDF… |
| 2026-12-10 15:21:37 | [LitoPDF.FontSubset](https://www.nuget.org/packages/LitoPDF.FontSubset) | 2026.12.0 | Intelis,FossPDF and QuestPDF… | Font subsetting for LitoPDF on top of the HarfBuzz subsetter. |
| 2026-12-10 15:27:06 | [CData.AdobeExperienceManager](https://www.nuget.org/packages/CData.AdobeExperienceManager) | 26.0.9839 | CData Software, Inc. | Enables you to use standard drivers to connect to Adobe Experience Manager obje… |
| 2026-12-10 15:28:43 | [CData.ClaudeCompliance](https://www.nuget.org/packages/CData.ClaudeCompliance) | 26.0.9839 | CData Software, Inc. | Enables you to use standard drivers to connect to the Claude Compliance API - A… |
| 2026-12-10 15:28:44 | [CData.ClaudeCompliance.EntityFrameworkCore10](https://www.nuget.org/packages/CData.ClaudeCompliance.EntityFrameworkCore10) | 26.0.9839 | CData Software, Inc. | Enables you to use standard drivers to connect to the Claude Compliance API - A… |
| 2026-12-10 15:31:19 | [Osfx.AgentAuth](https://www.nuget.org/packages/Osfx.AgentAuth) | 0.6.9-preview | iosama | Osfx Agent Auth (preview): agents register with your app, a signed-in user appr… |
| 2026-12-10 15:31:22 | [Osfx.Ai](https://www.nuget.org/packages/Osfx.Ai) | 0.6.9-preview | iosama | Osfx model access: a Microsoft.Extensions.AI chat client from one connection st… |
| 2026-12-10 15:32:02 | [CData.Linear.EntityFrameworkCore10](https://www.nuget.org/packages/CData.Linear.EntityFrameworkCore10) | 26.0.9839 | CData Software, Inc. | Enables you to use standard drivers to connect to Linear objects. Just specify… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
