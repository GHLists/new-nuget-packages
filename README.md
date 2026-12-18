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

## Latest list — 2026-12-18 00:20 UTC

New packages created between 2026-12-17 23:19 UTC and 2026-12-18 00:20 UTC.

[Full CSV](data/new-nuget-packages-2026-12-18T00-20-59-584568Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-17 23:21:38 | [Holos.Foundation.Data](https://www.nuget.org/packages/Holos.Foundation.Data) | 0.7.0 | Jesús Alejandro Molina Peñahe… | Seeds versionados y procesamiento por lotes en .NET. |
| 2026-12-17 23:21:39 | [Holos.Foundation.Data.EFCore](https://www.nuget.org/packages/Holos.Foundation.Data.EFCore) | 0.7.0 | Jesús Alejandro Molina Peñahe… | Seeds transaccionales y diagnóstico de comandos relacionales para EF Core. |
| 2026-12-17 23:21:40 | [Holos.Foundation.Data.PostgreSql](https://www.nuget.org/packages/Holos.Foundation.Data.PostgreSql) | 0.7.0 | Jesús Alejandro Molina Peñahe… | Cargas binarias para PostgreSQL con EF Core. |
| 2026-12-17 23:23:04 | [FluentPdf](https://www.nuget.org/packages/FluentPdf) | 1.0.0 | FluentPdf contributors | A small, dependency-free library for creating PDF documents such as invoices an… |
| 2026-12-17 23:29:59 | [PdfOmnibus.Html](https://www.nuget.org/packages/PdfOmnibus.Html) | 2.0.0 | Hicham Chfiri | HTML and CSS to PDF for PdfOmnibus: print templates (invoices, reports, letters… |
| 2026-12-17 23:30:00 | [PdfOmnibus](https://www.nuget.org/packages/PdfOmnibus) | 2.0.0 | Hicham Chfiri | A PDF library written from ISO 32000: create and lay out documents, open and ed… |
| 2026-12-17 23:30:01 | [PdfOmnibus.Fo](https://www.nuget.org/packages/PdfOmnibus.Fo) | 2.0.0 | Hicham Chfiri | XSL-FO for PdfOmnibus: XML and an XSLT stylesheet in, PDF out. Formats the part… |
| 2026-12-17 23:30:01 | [PdfOmnibus.Shaping.HarfBuzz](https://www.nuget.org/packages/PdfOmnibus.Shaping.HarfBuzz) | 2.0.0 | Hicham Chfiri | Text shaping for PdfOmnibus with HarfBuzz: ligatures, marks on letters, Arabic… |
| 2026-12-17 23:38:19 | [Platform.Maui.Themes.Impeller](https://www.nuget.org/packages/Platform.Maui.Themes.Impeller) | 0.1.0-beta | aritchie,redth | Platform.Maui.Themes on the Impeller-drawn .NET MAUI backend: the theme's color… |
| 2026-12-17 23:38:20 | [Platform.Maui.Themes.Skia](https://www.nuget.org/packages/Platform.Maui.Themes.Skia) | 0.1.0-beta | aritchie,redth | Platform.Maui.Themes on the Skia-drawn .NET MAUI backend: the theme's colors, f… |
| 2026-12-17 23:38:21 | [Platform.Maui.Themes](https://www.nuget.org/packages/Platform.Maui.Themes) | 0.1.0-beta | aritchie,redth | Full themes for .NET MAUI apps, switchable at runtime: Cupertino, Material 3, F… |
| 2026-12-17 23:38:22 | [Platform.Maui.Themes.Graphics](https://www.nuget.org/packages/Platform.Maui.Themes.Graphics) | 0.1.0-beta | aritchie,redth | Platform.Maui.Themes on the Microsoft.Maui.Graphics-drawn .NET MAUI backend: th… |
| 2026-12-17 23:41:19 | [ArdeshirV.Forms](https://www.nuget.org/packages/ArdeshirV.Forms) | 5.0.2 | ArdeshirV | Everyday Windows Forms components: gradient-fading FormBase, About box, error h… |
| 2026-12-17 23:50:59 | [Mauve.Oci](https://www.nuget.org/packages/Mauve.Oci) | 0.1.0 | mauve | Digest-pinned OCI registry client primitives: reference parsing, authentication… |
| 2026-12-17 23:51:01 | [Mauve.Oci.Storage](https://www.nuget.org/packages/Mauve.Oci.Storage) | 0.1.0 | mauve | Anonymous digest-pinned OCI image pulls that verify blobs and publish them into… |
| 2026-12-18 00:01:41 | [riri.arcframework.Interfaces](https://www.nuget.org/packages/riri.arcframework.Interfaces) | 1.0.0 | Rirurin | A tool for editing Arc asset files in Persona 3 Reload |
| 2026-12-18 00:14:37 | [Lip.Sdk](https://www.nuget.org/packages/Lip.Sdk) | 0.49.0 | LeviMC | C# SDK for the lip package format, catalogue, deep links, and workspace operati… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
