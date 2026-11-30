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

## Latest list — 2026-11-30 00:20 UTC

New packages created between 2026-11-29 23:19 UTC and 2026-11-30 00:20 UTC.

[Full CSV](data/new-nuget-packages-2026-11-30T00-20-01-726833Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-11-29 23:21:43 | [ScipSharp.Indexer.Cap](https://www.nuget.org/packages/ScipSharp.Indexer.Cap) | 26.11.8721 | SCIP Maintainers | Native C# SCIP indexer for SAP CAP CDS (CDL, CSN). |
| 2026-11-29 23:22:25 | [ScipSharp.Indexer.Ui5](https://www.nuget.org/packages/ScipSharp.Indexer.Ui5) | 26.11.8721 | SCIP Maintainers | Native C# SCIP indexer for SAP UI5 / Fiori (XML views, manifest.json, OData EDM… |
| 2026-11-29 23:33:42 | [Neemle.JsonLite](https://www.nuget.org/packages/Neemle.JsonLite) | 0.1.0 | Neemle | A source generator that writes a System.Text.Json reader and writer for each of… |
| 2026-11-29 23:43:20 | [Adinet.Mapping](https://www.nuget.org/packages/Adinet.Mapping) | 0.1.0 | Adinet.Mapping contributors | Independent object mapper with a source-compatible subset of the AutoMapper 14… |
| 2026-11-29 23:47:03 | [Flax](https://www.nuget.org/packages/Flax) | 2026.11.29 | Alexander Lindsay | A UI layout library for FSharp, based on the Clay library for C. Allows for the… |
| 2026-11-29 23:48:32 | [Linen](https://www.nuget.org/packages/Linen) | 2026.11.29 | Alexander Lindsay | Combines Flax with Elmish in a nice package to make it easy to use them both wi… |
| 2026-11-29 23:48:44 | [Flax.Renderers.Monogame](https://www.nuget.org/packages/Flax.Renderers.Monogame) | 2026.11.29 | Alexander Lindsay | A flax renderer for Monogame |
| 2026-11-29 23:49:04 | [Flax.Renderers.Raylib](https://www.nuget.org/packages/Flax.Renderers.Raylib) | 2026.11.29 | Alexander Lindsay | A flax renderer for Raylib |
| 2026-11-29 23:53:12 | [Flax.Renderers.Brutal](https://www.nuget.org/packages/Flax.Renderers.Brutal) | 2026.11.29 | Alexander Lindsay | A flax renderer for BRUTAL |
| 2026-11-30 00:05:18 | [FindUnusedMembers](https://www.nuget.org/packages/FindUnusedMembers) | 1.0.0 | Kirill Osenkov | Lists types and members of an assembly that are not reachable from a set of con… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
