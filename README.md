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

## Latest list — 2026-12-31 05:21 UTC

New packages created between 2026-12-31 04:20 UTC and 2026-12-31 05:21 UTC.

[Full CSV](data/new-nuget-packages-2026-12-31T05-21-24-057009Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-31 04:26:26 | [Apitez.Gotm](https://www.nuget.org/packages/Apitez.Gotm) | 0.1.0 | Apitez.Gotm Contributors | Lightweight, local-only OpenAPI documentation UI and same-origin API runner for… |
| 2026-12-31 04:37:10 | [Mavalonia.Markdown](https://www.nuget.org/packages/Mavalonia.Markdown) | 0.54.0 | MagnusLidbom | Finds the errors in a markdown text, such as a Mermaid diagram that can't be dr… |
| 2026-12-31 05:01:15 | [DragoAnt.Configuration.Expressions.Azure](https://www.nuget.org/packages/DragoAnt.Configuration.Expressions.Azure) | 0.2.0 | DragoAnt | Azure for expressions in .NET configuration values: write ~{azure-secret(vault,… |
| 2026-12-31 05:01:15 | [DragoAnt.Configuration.Expressions.Aws](https://www.nuget.org/packages/DragoAnt.Configuration.Expressions.Aws) | 0.2.0 | DragoAnt | AWS for expressions in .NET configuration values: write ~{aws-secret(name)} or… |
| 2026-12-31 05:01:16 | [DragoAnt.Configuration.Expressions](https://www.nuget.org/packages/DragoAnt.Configuration.Expressions) | 0.2.0 | DragoAnt | Your .NET settings file has a password, or you edit it for every branch. Write… |
| 2026-12-31 05:03:23 | [XDoc.PDF.Wpf.Vb.Edit.Image.Copy.Paste.Cut](https://www.nuget.org/packages/XDoc.PDF.Wpf.Vb.Edit.Image.Copy.Paste.Cut) | 12.6.0 | RasterEdge | Copy, paste, cut image from PDF page WPF VB.NET Guide: This package includes VB… |
| 2026-12-31 05:04:04 | [XDoc.PDF.Wpf.Vb.Edit.Image.Read](https://www.nuget.org/packages/XDoc.PDF.Wpf.Vb.Edit.Image.Read) | 12.6.0 | RasterEdge | Read, extract images from PDF WPF VB.NET Guide: This package includes VB.NET sa… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
