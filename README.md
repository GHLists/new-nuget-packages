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

## Latest list — 2027-01-01 17:19 UTC

New packages created between 2027-01-01 16:19 UTC and 2027-01-01 17:19 UTC.

[Full CSV](data/new-nuget-packages-2027-01-01T17-19-15-041449Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2027-01-01 16:20:16 | [Doo.Logging.Sql.Common](https://www.nuget.org/packages/Doo.Logging.Sql.Common) | 0.5.0-beta | Doo工作室 | Doo.Logging shared SQL reader base: unified query/tail/follow/count logic with… |
| 2027-01-01 16:32:06 | [Qavren.Edge.Ingestion.Rag](https://www.nuget.org/packages/Qavren.Edge.Ingestion.Rag) | 1.1.0 | Qavren Solutions LLC | Request-scoped retrieval and citations over Qavren.Edge ingestion collections. |
| 2027-01-01 16:40:52 | [Hits.Logging](https://www.nuget.org/packages/Hits.Logging) | 1.2.0 | XQ | Hits.Logging 轻量级 .NET 日志组件，支持分类目录、结构化日志、异步批量写入和滚动归档。 |
| 2027-01-01 16:41:19 | [Hits.Logging.Extensions.Logging](https://www.nuget.org/packages/Hits.Logging.Extensions.Logging) | 1.2.0 | XQ | 支持通过微软 DI 注入原生 Hits.Logging.Logger，并通过 Microsoft.Extensions.Logging 写入分类日志、结构化属… |
| 2027-01-01 16:45:09 | [WJb.AI](https://www.nuget.org/packages/WJb.AI) | 1.0.0-alpha | UkrGuru | Reserved package name for future WJb.AI development. This package currently con… |
| 2027-01-01 16:58:00 | [LiteDS.Icons](https://www.nuget.org/packages/LiteDS.Icons) | 0.0.3 | Rahman HP | 1,293 free icons for WinUI 3 in Stroke, Solid and Twotone, drawn on a 24px grid… |
| 2027-01-01 16:59:30 | [LiteDS.Logos](https://www.nuget.org/packages/LiteDS.Logos) | 0.0.3 | Rahman HP | Brand logos as a WinUI 3 control: 1,981 brands, 2,516 logos, icon and wordmark. |
| 2027-01-01 17:01:15 | [FSharp.Wasm.Forecast](https://www.nuget.org/packages/FSharp.Wasm.Forecast) | 0.2.8-preview | The fsharp-wasm contributors | A named driver model over months, quarters and years: formulas by row name, fol… |
| 2027-01-01 17:04:53 | [AgredoApplication.AppBridge](https://www.nuget.org/packages/AgredoApplication.AppBridge) | 0.1.0 | Agredo | Lists that one app leaves for another app of the same developer on the same dev… |
| 2027-01-01 17:04:54 | [AgredoApplication.Maui.AppBridge](https://www.nuget.org/packages/AgredoApplication.Maui.AppBridge) | 0.1.0 | Agredo | Lets the .NET MAUI apps of one developer leave data for each other on the same… |
| 2027-01-01 17:09:21 | [IT.Tangdao.Bridge](https://www.nuget.org/packages/IT.Tangdao.Bridge) | 0.0.1 | liuxin | 一个通信工具类库包 |
| 2027-01-01 17:10:30 | [Pomme.CoreServices](https://www.nuget.org/packages/Pomme.CoreServices) | 1.0.0 | Alexandre Mutel | Core Services and Security bindings for .NET on macOS. |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
