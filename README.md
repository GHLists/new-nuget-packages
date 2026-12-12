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

## Latest list — 2026-12-12 11:20 UTC

New packages created between 2026-12-12 10:18 UTC and 2026-12-12 11:20 UTC.

[Full CSV](data/new-nuget-packages-2026-12-12T11-20-40-711566Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-12 10:18:45 | [IconSvgTest.Throwaway20261212](https://www.nuget.org/packages/IconSvgTest.Throwaway20261212) | 1.0.1 | security-test | Throwaway package for coordinated security testing of icon handling. Contains n… |
| 2026-12-12 10:25:17 | [Juice.Observability.Rum.Contracts](https://www.nuget.org/packages/Juice.Observability.Rum.Contracts) | 2.2.0 | Creatorflow.io | Shared contract of Pavellis Observability Browser RUM: attribute names, limits,… |
| 2026-12-12 10:25:18 | [Juice.Observability](https://www.nuget.org/packages/Juice.Observability) | 2.2.0 | Creatorflow.io | Pavellis Observability core: store sampling, worker heartbeats and status, the… |
| 2026-12-12 10:37:46 | [EFCore.RichDomain](https://www.nuget.org/packages/EFCore.RichDomain) | 1.0.16 | Mohamed Hamdy Merzban | Write EF Core business logic with OOP patterns, as if every entity were in memo… |
| 2026-12-12 10:37:47 | [EFCore.RichDomain.Annotations](https://www.nuget.org/packages/EFCore.RichDomain.Annotations) | 1.0.4 | Mohamed Hamdy Merzban | Attributes for EFCore.RichDomain, the source generator that lets you write EF C… |
| 2026-12-12 10:38:44 | [CliffFormat.Authoring](https://www.nuget.org/packages/CliffFormat.Authoring) | 1.1.0 | CLIFF contributors | Source-level authoring attributes for CLIFF: declare keys and metadata in C# an… |
| 2026-12-12 10:38:49 | [CliffFormat.I18n](https://www.nuget.org/packages/CliffFormat.I18n) | 1.1.0 | CLIFF contributors | CLIFF-native runtime localization for .NET: catalog, scoped keys, fallback, aut… |
| 2026-12-12 10:38:50 | [CliffFormat.I18n.Generators](https://www.nuget.org/packages/CliffFormat.I18n.Generators) | 1.1.0 | CLIFF contributors | Roslyn generator and analyzer for CliffFormat.I18n: typed entry keys and compil… |
| 2026-12-12 10:41:20 | [TesseractOcrAdaptivePreprocessor](https://www.nuget.org/packages/TesseractOcrAdaptivePreprocessor) | 1.0.0 | Kees van Spelde | Optional image preprocessing for OCR pipelines with Magick.NET. |
| 2026-12-12 10:52:08 | [CheeseSolutions.Avalonia.Desktop](https://www.nuget.org/packages/CheeseSolutions.Avalonia.Desktop) | 0.17.0 | CheeseSolutions contributors | CheeseSolutions for Avalonia desktop apps: UseCheeseDesktop sets the X11 WM_CLA… |
| 2026-12-12 10:52:36 | [MetaFrm.SQLite.SQLiteHelper.net11.0](https://www.nuget.org/packages/MetaFrm.SQLite.SQLiteHelper.net11.0) | 11.0.1 | dsun | Meta Framework (Multi platform & Meta management) |
| 2026-12-12 10:54:27 | [code-ratchet](https://www.nuget.org/packages/code-ratchet) | 0.5.0 | johanpearson | Score each C# file from 1 to 10 and fail CI when a changed file scores lower th… |
| 2026-12-12 10:59:49 | [MetaFrm.Service.MemoryService.net11.0](https://www.nuget.org/packages/MetaFrm.Service.MemoryService.net11.0) | 11.0.1 | dsun | Meta Framework (Multi platform & Meta management) |
| 2026-12-12 11:01:48 | [InstantAIGate.Client.Imaging](https://www.nuget.org/packages/InstantAIGate.Client.Imaging) | 1.9.1 | Instancium | Optional SkiaSharp-backed multimodal image preparation and context-budget compr… |
| 2026-12-12 11:06:55 | [MetaFrm.Service.ImageService.net11.0](https://www.nuget.org/packages/MetaFrm.Service.ImageService.net11.0) | 11.0.1 | dsun | Meta Framework (Multi platform & Meta management) |
| 2026-12-12 11:09:45 | [Firebreak](https://www.nuget.org/packages/Firebreak) | 1.0.0 | Ben Mazzarol | Located failures and Result pipelines for Roslyn source generators |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
