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

## Latest list — 2027-01-01 23:21 UTC

New packages created between 2027-01-01 22:20 UTC and 2027-01-01 23:21 UTC.

[Full CSV](data/new-nuget-packages-2027-01-01T23-21-01-641236Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2027-01-01 22:30:02 | [FSharp.Wasm.Elmish](https://www.nuget.org/packages/FSharp.Wasm.Elmish) | 0.2.10-preview | The fsharp-wasm contributors | The Elmish loop as data: programs with a pure update, commands and subscription… |
| 2027-01-01 22:32:24 | [Pushkin](https://www.nuget.org/packages/Pushkin) | 0.1.0 | Meerownymous | Sends a push to a phone through the HTTP v1 API of Firebase, on iOS and Android. |
| 2027-01-01 22:32:58 | [Evergine.Bindings.SDL3](https://www.nuget.org/packages/Evergine.Bindings.SDL3) | 2027.1.1.1 | Evergine Team | Low-level bindings for SDL 3 used in Evergine |
| 2027-01-01 22:33:43 | [Tedd.HwTopology](https://www.nuget.org/packages/Tedd.HwTopology) | 0.1.2 | Tedd Hansen | Hardware topology discovery and placement for .NET 10 on Windows and Linux: log… |
| 2027-01-01 22:39:48 | [Skan](https://www.nuget.org/packages/Skan) | 1.1.0 | Damian Tarnowski | Reads documents from strangers and gives back text a program or a language mode… |
| 2027-01-01 22:39:52 | [Skan.Extensions.AI](https://www.nuget.org/packages/Skan.Extensions.AI) | 1.1.0 | Damian Tarnowski | Tools for Microsoft.Extensions.AI that let a language model read your documents… |
| 2027-01-01 22:39:59 | [Skan.Tool](https://www.nuget.org/packages/Skan.Tool) | 1.1.0 | Damian Tarnowski | Reads PDF, Word, Excel, PowerPoint, OpenDocument, RTF, EPUB, HTML, CSV, XML and… |
| 2027-01-01 22:44:58 | [RapidClustering.Hdbscan](https://www.nuget.org/packages/RapidClustering.Hdbscan) | 0.3.0 | Thobias Bonnard | HDBSCAN clustering for large data sets: it finds the number of clusters and the… |
| 2027-01-01 22:48:49 | [Replycate](https://www.nuget.org/packages/Replycate) | 0.1.0 | Meerownymous | The refusals that most use cases share, as small objects: NoSuch, Incomplete, U… |
| 2027-01-01 22:52:34 | [Veynt.Sdk](https://www.nuget.org/packages/Veynt.Sdk) | 0.1.1 | Velbyr LLC | Veynt identity, licensing, entitlements, and signed delivery for .NET. |
| 2027-01-01 22:59:36 | [KiteOut.Email](https://www.nuget.org/packages/KiteOut.Email) | 0.1.0 | KiteOut | KiteOut server-side email client and webhook verification |
| 2027-01-01 23:11:58 | [Bilrost.FixedWidth.SourceGenerators](https://www.nuget.org/packages/Bilrost.FixedWidth.SourceGenerators) | 1.6.0 | Bilrost | Source generator emitting fixed-width column layout, line mapper, line writer a… |
| 2027-01-01 23:12:02 | [Bilrost.Mapping](https://www.nuget.org/packages/Bilrost.Mapping) | 1.6.0 | Bilrost | Mapping attributes for Bilrost source generators: one [Field] attribute drives… |
| 2027-01-01 23:12:06 | [Bilrost.Excel.SourceGenerators](https://www.nuget.org/packages/Bilrost.Excel.SourceGenerators) | 1.6.0 | Bilrost | Source generator emitting an Excel row mapper and a reader factory from the Bil… |
| 2027-01-01 23:12:06 | [Bilrost.Csv.SourceGenerators](https://www.nuget.org/packages/Bilrost.Csv.SourceGenerators) | 1.6.0 | Bilrost | Source generator emitting CSV row mappers from the Bilrost [Field] attributes. |
| 2027-01-01 23:12:07 | [Bilrost.Data.SourceGenerators](https://www.nuget.org/packages/Bilrost.Data.SourceGenerators) | 1.6.0 | Bilrost | Source generator emitting the database parameter factory, value binder, and wri… |
| 2027-01-01 23:12:25 | [SampSharp.OpenMp.Extensions.UI](https://www.nuget.org/packages/SampSharp.OpenMp.Extensions.UI) | 1.0.0-prerelease1 | Tim Potze | Data bound user interfaces built from player text draws, for SampSharp game mod… |
| 2027-01-01 23:12:27 | [SampSharp.OpenMp.Extensions.UI.Editor](https://www.nuget.org/packages/SampSharp.OpenMp.Extensions.UI.Editor) | 1.0.0-prerelease1 | Tim Potze | In-game editor for the views of SampSharp.OpenMp.Extensions.UI. Meant for devel… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
