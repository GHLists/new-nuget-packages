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

## Latest list — 2026-12-08 18:20 UTC

New packages created between 2026-12-08 17:20 UTC and 2026-12-08 18:20 UTC.

[Full CSV](data/new-nuget-packages-2026-12-08T18-20-05-914733Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-08 17:29:53 | [Frontrun](https://www.nuget.org/packages/Frontrun) | 0.1.0 | Daniel Doubrovkine | Run the .NET tests most likely to fail first, based on the code you changed and… |
| 2026-12-08 17:29:54 | [Frontrun.MSTest](https://www.nuget.org/packages/Frontrun.MSTest) | 0.1.0 | Daniel Doubrovkine | Run only the MSTest tests most likely to fail, based on the code you changed an… |
| 2026-12-08 17:29:54 | [Frontrun.NUnit](https://www.nuget.org/packages/Frontrun.NUnit) | 0.1.0 | Daniel Doubrovkine | Run the NUnit tests most likely to fail first, based on the code you changed an… |
| 2026-12-08 17:29:55 | [Frontrun.Xunit](https://www.nuget.org/packages/Frontrun.Xunit) | 0.1.0 | Daniel Doubrovkine | Run the xUnit v3 tests most likely to fail first, based on the code you changed… |
| 2026-12-08 17:30:33 | [Wiknap.AspNetCore.SearchEngines](https://www.nuget.org/packages/Wiknap.AspNetCore.SearchEngines) | 1.0.3 | Wiknap | robots.txt, sitemap.xml and a single-page app fallback that answers search engi… |
| 2026-12-08 17:36:39 | [ZatcaQrCode](https://www.nuget.org/packages/ZatcaQrCode) | 1.0.0 | ahmadnedal | Create, read and validate the QR code on Saudi ZATCA e-invoices (Fatoora, Phase… |
| 2026-12-08 17:40:57 | [C-Sharp-V.Analyzer-Debug](https://www.nuget.org/packages/C-Sharp-V.Analyzer-Debug) | 2.2.0 | David Le Bansais | Roslyn-based analysis of documentation tags to support code contracts. |
| 2026-12-08 17:40:59 | [C-Sharp-V.Analyzer](https://www.nuget.org/packages/C-Sharp-V.Analyzer) | 2.2.0 | David Le Bansais | Roslyn-based analysis of documentation tags to support code contracts. |
| 2026-12-08 17:41:33 | [NovelAiImageSdk](https://www.nuget.org/packages/NovelAiImageSdk) | 0.3.1 | xinvxueyuan | NovelAI image-generation SDK with Chrome-fingerprinted transport |
| 2026-12-08 17:44:21 | [Signet.License](https://www.nuget.org/packages/Signet.License) | 1.0.1 | Signet | Licensing for .NET apps: activate, check offline, re-check, free a seat, find u… |
| 2026-12-08 17:52:48 | [PA.UnitSystemConverter](https://www.nuget.org/packages/PA.UnitSystemConverter) | 0.0.1 | PA.UnitSystemConverter | Package Description |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
