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

## Latest list — 2026-12-12 10:18 UTC

New packages created between 2026-12-12 09:19 UTC and 2026-12-12 10:18 UTC.

[Full CSV](data/new-nuget-packages-2026-12-12T10-18-41-114502Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-12 09:20:38 | [B2R2.FParsec](https://www.nuget.org/packages/B2R2.FParsec) | 2.0.0 | Stephan Tolksdorf | FParsec is a parser combinator library for F#. This is the fork of FParsec that… |
| 2026-12-12 09:31:26 | [IntrepidDeveloper.Aspire.Hosting.Railway.MongoDB](https://www.nuget.org/packages/IntrepidDeveloper.Aspire.Hosting.Railway.MongoDB) | 17.1.0 | Chris Vanderplank / Intrepid… | Publish official Aspire MongoDB resources as Railway-managed MongoDB on deploy. |
| 2026-12-12 09:31:27 | [IntrepidDeveloper.Aspire.Hosting.Railway.MySql](https://www.nuget.org/packages/IntrepidDeveloper.Aspire.Hosting.Railway.MySql) | 17.1.0 | Chris Vanderplank / Intrepid… | Publish official Aspire MySQL resources as Railway-managed MySQL on deploy. |
| 2026-12-12 09:44:14 | [LizoLayout](https://www.nuget.org/packages/LizoLayout) | 0.0.1 | Juan Chávez | Name reservation for the Lizo layout engine. The implementation starts at 0.1.0. |
| 2026-12-12 09:49:23 | [LoggingNetwork.Client](https://www.nuget.org/packages/LoggingNetwork.Client) | 0.1.0 | Adam Salisbury | An ILogger provider that sends an application's logs to logging.network in the… |
| 2026-12-12 09:50:31 | [Mediana.Codecs.HuffYuv](https://www.nuget.org/packages/Mediana.Codecs.HuffYuv) | 0.1.88 | Vadim Belov | Managed multimedia building blocks for .NET. |
| 2026-12-12 09:53:44 | [NuciWeb.Geolocation](https://www.nuget.org/packages/NuciWeb.Geolocation) | 1.0.0 | Horațiu Mlendea | IP geolocation lookup wrapper |
| 2026-12-12 09:58:01 | [Mafesoft.Maui.PdfViewer](https://www.nuget.org/packages/Mafesoft.Maui.PdfViewer) | 1.0.0 | Federico Mazzanti | Cross-platform PDF viewer control for .NET MAUI. One rendering engine for every… |
| 2026-12-12 09:58:11 | [OpenEInvoice.Validator](https://www.nuget.org/packages/OpenEInvoice.Validator) | 1.0.0 | OpenEInvoice contributors | Validation for OpenEInvoice: checks an e-invoice XML file or a ZUGFeRD / Factur… |
| 2026-12-12 09:58:12 | [OpenEInvoice.Excel](https://www.nuget.org/packages/OpenEInvoice.Excel) | 1.0.0 | OpenEInvoice contributors | Excel export for OpenEInvoice: converts an e-invoice (ZUGFeRD, Factur-X, XRechn… |
| 2026-12-12 09:58:13 | [OpenEInvoice.Pdf](https://www.nuget.org/packages/OpenEInvoice.Pdf) | 1.0.0 | OpenEInvoice contributors | PDF/A-3 support for OpenEInvoice: embed ZUGFeRD, Factur-X and XRechnung invoice… |
| 2026-12-12 09:58:13 | [OpenEInvoice](https://www.nuget.org/packages/OpenEInvoice) | 1.0.0 | OpenEInvoice contributors | Community-maintained open-source .NET library for reading and creating e-invoic… |
| 2026-12-12 10:11:48 | [Soenneker.Email.Parser](https://www.nuget.org/packages/Soenneker.Email.Parser) | 11.0.1 | Jake Soenneker | A high-performance span-based email address parser and validator for .NET with… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
