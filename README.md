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

## Latest list — 2026-11-30 05:20 UTC

New packages created between 2026-11-30 04:21 UTC and 2026-11-30 05:20 UTC.

[Full CSV](data/new-nuget-packages-2026-11-30T05-20-30-590019Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-11-30 04:30:12 | [MagicEF.Analyzers](https://www.nuget.org/packages/MagicEF.Analyzers) | 0.1.1 | Lance Wright | Roslyn analyzers that enforce the MagicEF repository protocol. |
| 2026-11-30 04:30:13 | [MagicEF.Cli](https://www.nuget.org/packages/MagicEF.Cli) | 0.1.1 | Lance Wright | EF-aware repository protocol scaffolding and validation tool. |
| 2026-11-30 04:30:14 | [MagicEF.Protocol](https://www.nuget.org/packages/MagicEF.Protocol) | 0.1.1 | Lance Wright | Runtime repository abstractions and DI helpers for the MagicEF protocol. |
| 2026-11-30 04:42:07 | [Dignite.Abp.BlobStoring.Imaging.SkiaSharp](https://www.nuget.org/packages/Dignite.Abp.BlobStoring.Imaging.SkiaSharp) | 10.7.7 | Dignite | SkiaSharp image contributors for ABP BlobStoring: store a JPEG as WebP, and tur… |
| 2026-11-30 04:44:18 | [TKCode.Arc.Editor](https://www.nuget.org/packages/TKCode.Arc.Editor) | 1.3.2 | TKCode.Arc contributors | Code editor engine for .NET, modelled on the Monaco editor: piece tree text buf… |
| 2026-11-30 04:44:48 | [TKCode.Arc.Editor.Controls](https://www.nuget.org/packages/TKCode.Arc.Editor.Controls) | 1.3.2 | TKCode.Arc contributors | Avalonia controls for the TKCode.Arc.Editor engine: CodeEditor, a code editor m… |
| 2026-11-30 04:45:04 | [TKCode.Arc.Editor.Lsp](https://www.nuget.org/packages/TKCode.Arc.Editor.Lsp) | 1.3.2 | TKCode.Arc contributors | Language Server Protocol client for the TKCode.Arc.Editor engine: JSON-RPC over… |
| 2026-11-30 04:50:25 | [TKCode.Arc.QrCode](https://www.nuget.org/packages/TKCode.Arc.QrCode) | 1.3.2 | TKCode.Arc contributors | QR code generator and control for TKCode.Arc: zero-dependency ISO/IEC 18004 enc… |
| 2026-11-30 04:56:29 | [CutsceneML.Formatter](https://www.nuget.org/packages/CutsceneML.Formatter) | 1.0.0 | CutsceneML.Formatter | Package Description |
| 2026-11-30 05:06:13 | [ArcWpf](https://www.nuget.org/packages/ArcWpf) | 0.1.0 | imnbwd | Lightweight WPF UI library with native control styles, adaptive themes, accent… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
