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

## Latest list — 2026-12-24 09:21 UTC

New packages created between 2026-12-24 08:22 UTC and 2026-12-24 09:21 UTC.

[Full CSV](data/new-nuget-packages-2026-12-24T09-21-11-063209Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-24 08:22:45 | [GoNet.Modules.Yaml](https://www.nuget.org/packages/GoNet.Modules.Yaml) | 1.6.0 | Roman Lytvyn | YAML reading and writing with the type resolution, key order and formatting of… |
| 2026-12-24 08:22:58 | [Moberg.Warp.Mediator](https://www.nuget.org/packages/Moberg.Warp.Mediator) | 11.0.0 | Moberg | In-memory mediator for .NET: requests, streams and pipeline behaviours, with so… |
| 2026-12-24 08:25:17 | [Ejafi.Analyzers](https://www.nuget.org/packages/Ejafi.Analyzers) | 1.0.0 | Ejafi Software | Enforces Ejafi Software's C# standards at build time with six custom rules and… |
| 2026-12-24 08:40:40 | [ProseReadability](https://www.nuget.org/packages/ProseReadability) | 1.0.0 | Jonathan Naylor | Counts words, sentences and syllables in English text and calculates Flesch Rea… |
| 2026-12-24 08:51:39 | [OurOwn.DocKit.Fonts.Cjk](https://www.nuget.org/packages/OurOwn.DocKit.Fonts.Cjk) | 0.6.11 | CTNS | Chinese (simplified) fonts for OurOwn DocKit PDFs: Noto Sans SC Regular and Bol… |
| 2026-12-24 08:56:36 | [TestResults.Utilities](https://www.nuget.org/packages/TestResults.Utilities) | 1.3.2.1 | progile AG | Additional elements and methods for variable manipulation for TestResults.io |
| 2026-12-24 08:57:00 | [TestResults.DragAndDropHelper](https://www.nuget.org/packages/TestResults.DragAndDropHelper) | 1.3.2 | progile AG | DragAndDrop helper methods for TestResults |
| 2026-12-24 09:00:23 | [Izayoi.Izsd](https://www.nuget.org/packages/Izayoi.Izsd) | 1.0.0 | Izayoi | A schema-first data format that represents records as ordered value arrays to r… |
| 2026-12-24 09:00:55 | [EstSign.Cli](https://www.nuget.org/packages/EstSign.Cli) | 0.1.1 | su-senka | The estsign command-line sample for EstSign.NET: create Estonian ASiC-E contain… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
