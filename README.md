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

## Latest list — 2026-12-06 07:21 UTC

New packages created between 2026-12-06 06:20 UTC and 2026-12-06 07:21 UTC.

[Full CSV](data/new-nuget-packages-2026-12-06T07-21-42-343552Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-06 06:20:21 | [Starling.linux-x64](https://www.nuget.org/packages/Starling.linux-x64) | 0.5.0 | Cody Mullins | The starling command-line tool. Renders web pages to PNG with the Starling web… |
| 2026-12-06 06:24:08 | [Starling.osx-arm64](https://www.nuget.org/packages/Starling.osx-arm64) | 0.5.0 | Cody Mullins | The starling command-line tool. Renders web pages to PNG with the Starling web… |
| 2026-12-06 06:24:13 | [Starling.win-x64](https://www.nuget.org/packages/Starling.win-x64) | 0.5.0 | Cody Mullins | The starling command-line tool. Renders web pages to PNG with the Starling web… |
| 2026-12-06 06:55:06 | [MetaEngine.Dart.GraphQL.Dio](https://www.nuget.org/packages/MetaEngine.Dart.GraphQL.Dio) | 1.0.0 | Jose A. Saldana Perez | Generate Dart/Dio clients from GraphQL SDL with typed request variables, JSON m… |
| 2026-12-06 06:56:19 | [MetaEngine.Dart.Protobuf.Dio](https://www.nuget.org/packages/MetaEngine.Dart.Protobuf.Dio) | 1.0.0 | José A. Saldaña Perez | Generate null-safe Dart models and Dio Connect JSON clients from Protobuf servi… |
| 2026-12-06 07:00:21 | [Univedo.Locations](https://www.nuget.org/packages/Univedo.Locations) | 2.0.1 | Stefan Becker | Client of the location service of the univedo server (reference perspective "Lo… |
| 2026-12-06 07:09:50 | [Awazira.Barcodes](https://www.nuget.org/packages/Awazira.Barcodes) | 1.0.0 | torck | Awazira.Barcodes: barcode encoders for .NET with SVG, PNG and module output. QR… |
| 2026-12-06 07:11:46 | [Awazira.Pdf.Analyzers](https://www.nuget.org/packages/Awazira.Pdf.Analyzers) | 1.0.0 | torck | Roslyn analyzers for code that uses Awazira.PDF: images and canvases without al… |
| 2026-12-06 07:11:47 | [Awazira.Pdf.Aviation](https://www.nuget.org/packages/Awazira.Pdf.Aviation) | 1.0.0 | torck | Industrial add-on for Awazira.PDF: part labels of aircraft components, built fr… |
| 2026-12-06 07:11:49 | [Awazira.Pdf.Barcodes.Industrial](https://www.nuget.org/packages/Awazira.Pdf.Barcodes.Industrial) | 1.0.0 | torck | Industrial add-on for Awazira.PDF: places the premium barcodes (GS1 DataBar, Mi… |
| 2026-12-06 07:11:51 | [Awazira.Pdf.Chemicals](https://www.nuget.org/packages/Awazira.Pdf.Chemicals) | 1.0.0 | torck | Industrial add-on for Awazira.PDF: CLP labels with the GHS pictograms and size… |
| 2026-12-06 07:11:53 | [Awazira.Pdf.Cli](https://www.nuget.org/packages/Awazira.Pdf.Cli) | 1.0.0 | torck | The awazira-pdf command-line tool: inspect, merge, split, rotate, stamp, extrac… |
| 2026-12-06 07:11:55 | [Awazira.Pdf.Conformity](https://www.nuget.org/packages/Awazira.Pdf.Conformity) | 1.0.0 | torck | Industrial add-on for Awazira.PDF: EU declarations of conformity and performanc… |
| 2026-12-06 07:11:58 | [Awazira.Pdf.Hosting](https://www.nuget.org/packages/Awazira.Pdf.Hosting) | 1.0.0 | torck | Dependency injection for Awazira.PDF: AddAwaziraPdf registers a font registry (… |
| 2026-12-06 07:12:02 | [Awazira.Pdf.Medical](https://www.nuget.org/packages/Awazira.Pdf.Medical) | 1.0.0 | torck | Industrial add-on for Awazira.PDF: UDI labels of medical devices with a GS1 Dat… |
| 2026-12-06 07:12:04 | [Awazira.Pdf.Previewer](https://www.nuget.org/packages/Awazira.Pdf.Previewer) | 1.0.0 | torck | A local web previewer for Awazira.PDF documents: serves the document to the bro… |
| 2026-12-06 07:12:06 | [Awazira.Pdf.Shaping.HarfBuzz](https://www.nuget.org/packages/Awazira.Pdf.Shaping.HarfBuzz) | 1.0.0 | torck | A text shaper for Awazira.PDF built on the HarfBuzz library: Devanagari and the… |
| 2026-12-06 07:12:09 | [Awazira.Pdf.Shaping.HarfBuzz.Hosting](https://www.nuget.org/packages/Awazira.Pdf.Shaping.HarfBuzz.Hosting) | 1.0.0 | torck | Turns on the HarfBuzz text shaper of Awazira.Pdf.Shaping.HarfBuzz for a hosted… |
| 2026-12-06 07:12:18 | [Awazira.Pdf.Testing](https://www.nuget.org/packages/Awazira.Pdf.Testing) | 1.0.0 | torck | Snapshot testing for Awazira.PDF with Verify: PDFs and composed documents becom… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
