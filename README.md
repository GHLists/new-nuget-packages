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

## Latest list — 2026-12-01 02:20 UTC

New packages created between 2026-12-01 01:19 UTC and 2026-12-01 02:20 UTC.

[Full CSV](data/new-nuget-packages-2026-12-01T02-20-24-478244Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-01 01:23:52 | [DZen.Ed448](https://www.nuget.org/packages/DZen.Ed448) | 1.0.0 | DZen.Ed448 | Managed scalar edwards448 arithmetic and RFC 8032 Ed448/Ed448ph signatures. Aut… |
| 2026-12-01 01:29:16 | [RoslynRules.SourceGenerator](https://www.nuget.org/packages/RoslynRules.SourceGenerator) | 1.0.261201.129 | Aaron Sulwer | Build-time source generator for RoslynRules. Emits pre-compiled rule delegates… |
| 2026-12-01 01:29:17 | [AggioLabs.Assistant.Core](https://www.nuget.org/packages/AggioLabs.Assistant.Core) | 0.1.1 | Aggio Labs | The core of the Claude Assistant plug-ins of Aggio Labs for Autodesk software:… |
| 2026-12-01 01:53:08 | [Beep.Pipeline.Templates](https://www.nuget.org/packages/Beep.Pipeline.Templates) | 1.0.0 | Beep.Pipeline.Templates | Package Description |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
