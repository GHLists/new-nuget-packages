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

## Latest list — 2026-12-11 22:19 UTC

New packages created between 2026-12-11 21:19 UTC and 2026-12-11 22:19 UTC.

[Full CSV](data/new-nuget-packages-2026-12-11T22-19-15-832397Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-11 21:42:53 | [GPAL.OCR](https://www.nuget.org/packages/GPAL.OCR) | 1.0.0 | Software Decisions, Inc. | Text reading for GPAL (Generally Positive Automation Library), with Tesseract.… |
| 2026-12-11 21:43:29 | [GPAL.PDF](https://www.nuget.org/packages/GPAL.PDF) | 1.0.0 | Software Decisions, Inc. | PDF reading for GPAL (Generally Positive Automation Library), with PDFium. Read… |
| 2026-12-11 21:51:04 | [Minos.NET.Extensions.AI.Decisions](https://www.nuget.org/packages/Minos.NET.Extensions.AI.Decisions) | 2.1.0 | Marcel Roozekrans | Adapters between Minos.NET's IDecisionClient and the IDecisionClient of Microso… |
| 2026-12-11 21:55:12 | [Shorthand.UmbracoSearchTools](https://www.nuget.org/packages/Shorthand.UmbracoSearchTools) | 19.0.0 | Karl-Johan Sjögren | Backoffice tools for Umbraco Search: clear the database cache for index values… |
| 2026-12-11 21:57:07 | [ITBees.NovitusSdf4](https://www.nuget.org/packages/ITBees.NovitusSdf4) | 8.0.1 | ITBees | Novitus SDF-4 fiscal device: VST protocol client (receipts, remote display emul… |
| 2026-12-11 22:00:08 | [FDL](https://www.nuget.org/packages/FDL) | 1.0.0 | geno-ymsg | Native file AND folder picker dialog for WinForms — combined file+folder select… |
| 2026-12-11 22:11:49 | [YappersHQ.AvatarManager.Shared](https://www.nuget.org/packages/YappersHQ.AvatarManager.Shared) | 1.0.0 | yappershq | Public contract for AvatarManager (IAvatarManagerShared), the scoreboard avatar… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
