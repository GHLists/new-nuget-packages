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

## Latest list — 2026-11-29 04:20 UTC

New packages created between 2026-11-29 03:21 UTC and 2026-11-29 04:20 UTC.

[Full CSV](data/new-nuget-packages-2026-11-29T04-20-18-207363Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-11-29 03:34:40 | [TKWF.Ext.UI.Abstractions](https://www.nuget.org/packages/TKWF.Ext.UI.Abstractions) | 0.1.1 | LoongBa.cn 龙爸出品 | TKWF 扩展：表现层页面装配契约抽象（UI.Abstractions——IPageContributor 页面贡献者契约）——ADR106 决策 1 / D… |
| 2026-11-29 03:34:40 | [Themia.Pdf.Typst](https://www.nuget.org/packages/Themia.Pdf.Typst) | 0.72.1 | Sarawut Phaekuntod | Themia neutral Typst PDF renderer — runs the pinned typst CLI out of process wi… |
| 2026-11-29 03:37:58 | [OneGTMLab.CitationShare](https://www.nuget.org/packages/OneGTMLab.CitationShare) | 1.0.0 | OneGTMLab | Citation share from a CSV of AI answers you checked by hand: how often your sit… |
| 2026-11-29 03:38:01 | [OneGTMLab.SamCrmCoverage](https://www.nuget.org/packages/OneGTMLab.SamCrmCoverage) | 1.0.0 | OneGTMLab | CRM coverage of a serviceable addressable market from a CSV of segments: accoun… |
| 2026-11-29 04:00:22 | [FuzzyFinder](https://www.nuget.org/packages/FuzzyFinder) | 0.0.1 | mammothb | Placeholder package reserving the FuzzyFinder package ID. C# fuzzy finder libra… |
| 2026-11-29 04:01:45 | [Glesity.Wasm.Data.Abstractions](https://www.nuget.org/packages/Glesity.Wasm.Data.Abstractions) | 0.1.0-alpha | Glesity | Zero-reflection, NativeAOT-compatible data attributes and repository abstractio… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
