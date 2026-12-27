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

## Latest list — 2026-12-27 14:20 UTC

New packages created between 2026-12-27 13:22 UTC and 2026-12-27 14:20 UTC.

[Full CSV](data/new-nuget-packages-2026-12-27T14-20-54-537891Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-27 13:36:14 | [IqdExchangeRates](https://www.nuget.org/packages/IqdExchangeRates) | 1.0.2 | TheKurdishProgrammer | Receive IQD per USD market rates in a .NET background service. Configure the po… |
| 2026-12-27 13:51:41 | [RenderLabels.QlaronPdf](https://www.nuget.org/packages/RenderLabels.QlaronPdf) | 1.2.0 | RenderLabels.com | Generate, inspect, validate, fill AcroForms, attach ZUGFeRD/Factur-X XML, encry… |
| 2026-12-27 13:51:47 | [RenderLabels.QlaronInvoice](https://www.nuget.org/packages/RenderLabels.QlaronInvoice) | 1.2.0 | RenderLabels.com | Build, validate, convert, and embed compliant European e-invoices (XRechnung 3.… |
| 2026-12-27 13:51:52 | [RenderLabels.QlaronEdi](https://www.nuget.org/packages/RenderLabels.QlaronEdi) | 1.2.0 | RenderLabels.com | Build, parse, validate, and convert UN/EDIFACT, ANSI X12, VDA, and BDEW message… |
| 2026-12-27 13:51:58 | [RenderLabels.QlaronXml](https://www.nuget.org/packages/RenderLabels.QlaronXml) | 1.2.0 | RenderLabels.com | Strict XXE-safe XML 1.1 parsing, XPath 3.1 evaluation, XSD 1.1, RELAX NG, Open… |
| 2026-12-27 13:52:14 | [RenderLabels.QlaronSheet](https://www.nuget.org/packages/RenderLabels.QlaronSheet) | 1.2.0 | RenderLabels.com | Read, create, recalculate (162 formulas), validate, and export Excel (XLSX, XLS… |
| 2026-12-27 13:52:20 | [RenderLabels.QlaronOffice](https://www.nuget.org/packages/RenderLabels.QlaronOffice) | 1.2.0 | RenderLabels.com | Create, edit, mail-merge, diff, redact, validate, and render DOCX, ODT 1.4, RTF… |
| 2026-12-27 13:52:26 | [RenderLabels.QlaronSlides](https://www.nuget.org/packages/RenderLabels.QlaronSlides) | 1.2.0 | RenderLabels.com | Create, merge, diff, redact, validate, and render PowerPoint (PPTX), ODP 1.4, M… |
| 2026-12-27 13:52:32 | [RenderLabels.QlaronCrypto](https://www.nuget.org/packages/RenderLabels.QlaronCrypto) | 1.2.0 | RenderLabels.com | Post-Quantum Cryptography & CBOM SDK: FIPS 203/204/205 (ML-KEM, ML-DSA, SLH-DSA… |
| 2026-12-27 13:52:47 | [RenderLabels.QlaronCharts](https://www.nuget.org/packages/RenderLabels.QlaronCharts) | 1.2.0 | RenderLabels.com | Render publication-grade SVG, HTML5, PNG, and PDF 2.0 charts across 41 visualiz… |
| 2026-12-27 13:52:53 | [RenderLabels.QlaronLayout](https://www.nuget.org/packages/RenderLabels.QlaronLayout) | 1.2.0 | RenderLabels.com | Deterministic hierarchical (Sugiyama), orthogonal, radial, and force-directed g… |
| 2026-12-27 13:52:59 | [RenderLabels.Qlaron](https://www.nuget.org/packages/RenderLabels.Qlaron) | 1.5.0 | RenderLabels.com | 100% Copyleft-Free Rust Browser Engine & Embeddable WebView Control SDK for .NE… |
| 2026-12-27 13:59:29 | [KiteKey.EntityFrameworkCore](https://www.nuget.org/packages/KiteKey.EntityFrameworkCore) | 0.5.0 | Kite & Key | Customer-scoped Entity Framework Core queries, tracked write guards and automat… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
