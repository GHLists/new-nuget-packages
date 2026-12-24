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

## Latest list — 2026-12-24 18:19 UTC

New packages created between 2026-12-24 17:23 UTC and 2026-12-24 18:19 UTC.

[Full CSV](data/new-nuget-packages-2026-12-24T18-19-01-923472Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-24 17:53:32 | [AndroidAssetStream](https://www.nuget.org/packages/AndroidAssetStream) | 1.0.0 | SupinePandora43 | Zero-copy managed Stream over Android APK assets via the AAsset NDK API, for .N… |
| 2026-12-24 17:56:07 | [theSTRIDEsPath.theGeneration](https://www.nuget.org/packages/theSTRIDEsPath.theGeneration) | 0.26.358.1755 | the STRIDEs Path by Juergen P… | A simple Gemini KI Text Generator. |
| 2026-12-24 18:05:45 | [CDS.CSharpScript2.AvaloniaEditor](https://www.nuget.org/packages/CDS.CSharpScript2.AvaloniaEditor) | 4.2.0 | Jon Shadforth | Cross-platform C# script editor control for Avalonia apps on Windows, macOS and… |
| 2026-12-24 18:06:34 | [SpanStructures](https://www.nuget.org/packages/SpanStructures) | 0.1.0 | Mehmet Akbulut | Allocation-free bounding volume hierarchies over spheres and other primitives (… |
| 2026-12-24 18:08:54 | [DylansTechStack.Pro.Features.EntityFramework](https://www.nuget.org/packages/DylansTechStack.Pro.Features.EntityFramework) | 0.67.0 | Dylan Snel | Stores Features with Entity Framework Core: the tables of the rules, the labels… |
| 2026-12-24 18:08:57 | [DylansTechStack.Pro.Features](https://www.nuget.org/packages/DylansTechStack.Pro.Features) | 0.67.0 | Dylan Snel | Features that an application switches on per tenant: a catalogue in code, rollo… |
| 2026-12-24 18:08:59 | [DylansTechStack.Pro.Features.Tenancy](https://www.nuget.org/packages/DylansTechStack.Pro.Features.Tenancy) | 0.67.0 | Dylan Snel | Connects Features to Tenancy: the grants, the switches and the labels belong to… |
| 2026-12-24 18:13:09 | [danisss9.MongoLite](https://www.nuget.org/packages/danisss9.MongoLite) | 0.1.0 | danisss9 | In-process, in-memory MongoDB server for .NET tests. Point the real MongoClient… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
