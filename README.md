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

## Latest list — 2026-12-20 05:18 UTC

New packages created between 2026-12-20 04:21 UTC and 2026-12-20 05:18 UTC.

[Full CSV](data/new-nuget-packages-2026-12-20T05-18-57-130721Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-20 04:41:12 | [Mdturin.InvoiceLint.Pdf.PdfPig](https://www.nuget.org/packages/Mdturin.InvoiceLint.Pdf.PdfPig) | 0.2.0 | Md. Mujahedul Azad | ZUGFeRD / Factur-X PDF input for InvoiceLint: reads the embedded invoice XML wi… |
| 2026-12-20 05:03:42 | [DemaConsulting.PdfKit.CJK](https://www.nuget.org/packages/DemaConsulting.PdfKit.CJK) | 0.1.0 | DEMA Consulting | Predefined CJK CMaps for DemaConsulting.PdfKit: the Adobe CMap resources of the… |
| 2026-12-20 05:03:43 | [DemaConsulting.PdfKit.Core](https://www.nuget.org/packages/DemaConsulting.PdfKit.Core) | 0.1.0 | DEMA Consulting | PDF reading, writing, and signing library for .NET (reads, creates, edits, merg… |
| 2026-12-20 05:03:45 | [DemaConsulting.PdfKit.Layout](https://www.nuget.org/packages/DemaConsulting.PdfKit.Layout) | 0.1.0 | DEMA Consulting | Layout analysis for DemaConsulting.PdfKit: groups extracted letters into words,… |
| 2026-12-20 05:03:45 | [DemaConsulting.PdfKit.Signing](https://www.nuget.org/packages/DemaConsulting.PdfKit.Signing) | 0.1.0 | DEMA Consulting | Digital signatures for DemaConsulting.PdfKit: signs PDF documents by incrementa… |
| 2026-12-20 05:03:46 | [DemaConsulting.PdfKit.Tool](https://www.nuget.org/packages/DemaConsulting.PdfKit.Tool) | 0.1.0 | DEMA Consulting | Command-line companion tool for the DemaConsulting.PdfKit PDF library: inspect,… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
