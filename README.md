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

## Latest list — 2026-12-21 22:19 UTC

New packages created between 2026-12-21 21:21 UTC and 2026-12-21 22:19 UTC.

[Full CSV](data/new-nuget-packages-2026-12-21T22-19-49-18153Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-21 21:23:49 | [DubUrl.Provider.FlightSql](https://www.nuget.org/packages/DubUrl.Provider.FlightSql) | 0.79.1 | Cédric L. Charlier | Apache Arrow Flight SQL URL mapping and ANSI SQL dialect for DubUrl. |
| 2026-12-21 21:23:51 | [DubUrl.Provider.FlightSql.Adbc](https://www.nuget.org/packages/DubUrl.Provider.FlightSql.Adbc) | 0.79.1 | Cédric L. Charlier | Apache Go ADBC driver factory for remote Flight SQL endpoints. |
| 2026-12-21 21:26:36 | [Filin.EventStore.Postgres](https://www.nuget.org/packages/Filin.EventStore.Postgres) | 0.1.0 | Pavel Petukhov | PostgreSQL-based IEventStore implementation with Dynamic Consistency Boundary (… |
| 2026-12-21 21:31:35 | [Nerdiq.Templates](https://www.nuget.org/packages/Nerdiq.Templates) | 0.1.0 | nerdiq - Joachim Bühler | Opinionated, production-oriented .NET application templates with async-first ex… |
| 2026-12-21 21:31:54 | [CodeBrix.Imaging.Drawing.GraphicsCore.ApacheLicenseForever](https://www.nuget.org/packages/CodeBrix.Imaging.Drawing.GraphicsCore.ApacheLicenseForever) | 1.0.355.1290 | Jeremy Ellis | The CodeBrix.Imaging.Drawing stroke-based drawing, painting, and highlighting l… |
| 2026-12-21 21:34:18 | [Lumen.Compiler.CLI](https://www.nuget.org/packages/Lumen.Compiler.CLI) | 0.0.3 | Lumen.Compiler.CLI | Lumen compiler and IR interpreter. |
| 2026-12-21 21:35:43 | [b4n1-regex](https://www.nuget.org/packages/b4n1-regex) | 0.1.0 | Bani Montoya | A regular-expression engine that cannot hang: thin .NET wrapper around the b4n1… |
| 2026-12-21 21:41:48 | [CodeBrix.Plotter.GraphicsCore.MitLicenseForever](https://www.nuget.org/packages/CodeBrix.Plotter.GraphicsCore.MitLicenseForever) | 1.0.355.1300 | Jeremy Ellis | The CodeBrix.Plotter plotting library - the same API - drawing charts and graph… |
| 2026-12-21 21:44:27 | [PocketCsvReader.Csvy](https://www.nuget.org/packages/PocketCsvReader.Csvy) | 2.115.0 | Cédric L. Charlier | Streams CSVY files with Frictionless YAML front matter using PocketCsvReader. |
| 2026-12-21 21:44:30 | [PocketCsvReader.Frictionless](https://www.nuget.org/packages/PocketCsvReader.Frictionless) | 2.115.0 | Cédric L. Charlier | Maps native Frictionless Data Package v2 table descriptors to PocketCsvReader c… |
| 2026-12-21 21:46:13 | [Kern.Compiler](https://www.nuget.org/packages/Kern.Compiler) | 0.1.5 | Kern.Compiler | Package Description |
| 2026-12-21 21:46:14 | [Kern.Sdk](https://www.nuget.org/packages/Kern.Sdk) | 0.1.5 | Kern.Sdk | Package Description |
| 2026-12-21 21:49:25 | [Adk360.Preview](https://www.nuget.org/packages/Adk360.Preview) | 1.1.0 | Digiex | Docs: https://digiex.github.io/Xbox360ADK/preview/ — adk360-preview: draws the… |
| 2026-12-21 21:50:05 | [BlazorHtmlEditor.RazorLight](https://www.nuget.org/packages/BlazorHtmlEditor.RazorLight) | 2.0.1 | Martin Zahálka | RazorLight integration for BlazorHtmlEditor: Razor template preview rendering,… |
| 2026-12-21 21:51:03 | [TradersPost](https://www.nuget.org/packages/TradersPost) | 0.3.1 | TradersPost | The TradersPost API client for C#. |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
