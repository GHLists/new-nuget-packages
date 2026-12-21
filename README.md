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

## Latest list — 2026-12-21 16:20 UTC

New packages created between 2026-12-21 15:20 UTC and 2026-12-21 16:20 UTC.

[Full CSV](data/new-nuget-packages-2026-12-21T16-20-17-231557Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-21 15:24:14 | [Crumpled.UmbracoHostedMcp.ExternalLogin](https://www.nuget.org/packages/Crumpled.UmbracoHostedMcp.ExternalLogin) | 1.0.0 | Crumpled Dog | Lets people choose their backoffice sign-in provider (Umbraco ID, Entra, Okta a… |
| 2026-12-21 15:31:34 | [Syndex.Firetail.NET](https://www.nuget.org/packages/Syndex.Firetail.NET) | 1.0.0 | SYNDEX | SYNDEX Firetail .NET SDK |
| 2026-12-21 15:33:29 | [SqlMigrationGuard.Analyzers](https://www.nuget.org/packages/SqlMigrationGuard.Analyzers) | 4.0.0 | Pratik C. Ghag | Real-time Roslyn Analyzer and CodeFix provider for EF Core C# migrations (SMG00… |
| 2026-12-21 15:39:40 | [HarfBuzz.Net](https://www.nuget.org/packages/HarfBuzz.Net) | 26.12.9695 | Curiosity GmbH | A pure C# port of the HarfBuzz text shaping engine: OpenType font parsing, shap… |
| 2026-12-21 15:45:49 | [Packata.Provisioners.Arrow](https://www.nuget.org/packages/Packata.Provisioners.Arrow) | 1.66.0 | Cédric L. Charlier | Optional Arrow-native database transfer negotiation for Packata provisioning. |
| 2026-12-21 15:46:19 | [TabbedWindow.WinForms.Scintilla](https://www.nuget.org/packages/TabbedWindow.WinForms.Scintilla) | 1.5.0 | Wouter Saaltink | The dark and light colours of TabbedWindow.WinForms for the Scintilla editor (S… |
| 2026-12-21 15:47:55 | [Cosmospro.Net.NF3e](https://www.nuget.org/packages/Cosmospro.Net.NF3e) | 2026.12.21.1545 | Cosmospro | Biblioteca para emissão da NF3e - Nota Fiscal de Energia Elétrica Eletrônica (m… |
| 2026-12-21 15:48:52 | [Parlam.TMS.ContentHub.Optimizely](https://www.nuget.org/packages/Parlam.TMS.ContentHub.Optimizely) | 1.0.2 | Parlam | Add-on that opens the Parlam TMS Content Hub translation app from Optimizely CM… |
| 2026-12-21 15:48:53 | [Parlam.TMS.ContentHub.Umbraco](https://www.nuget.org/packages/Parlam.TMS.ContentHub.Umbraco) | 1.0.8 | Parlam | Backoffice extension that opens the Parlam TMS Content Hub translation app from… |
| 2026-12-21 15:49:57 | [Jhanmn.PdfView](https://www.nuget.org/packages/Jhanmn.PdfView) | 0.1.0 | Jhanmn, PdfViewer.Avalonia co… | Avalonia UI PDF viewer controls (PdfView, PdfViewer) rendered with Avalonia's S… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
