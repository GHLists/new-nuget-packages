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

## Latest list — 2026-12-18 03:20 UTC

New packages created between 2026-12-18 02:19 UTC and 2026-12-18 03:20 UTC.

[Full CSV](data/new-nuget-packages-2026-12-18T03-20-51-640541Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-18 02:25:17 | [ArsWpfShell](https://www.nuget.org/packages/ArsWpfShell) | 1.3.1 | zyr | 燕软 WPF 通用壳层库：148 品牌主题系统（品牌族 × 明暗 × 风格 A/B/C，支持跟随系统）+ 通用转换器 + 壳层窗口（导航/状态栏/托盘/窗口位… |
| 2026-12-18 02:26:41 | [ktsu.ImGui.Monsoon](https://www.nuget.org/packages/ktsu.ImGui.Monsoon) | 4.0.0 | ktsu.dev contributors | A neon-noir theme and widget library for Dear ImGui: magenta, cyan and amber li… |
| 2026-12-18 02:26:45 | [ktsu.ImGui.Sortie](https://www.nuget.org/packages/ktsu.ImGui.Sortie) | 4.0.0 | ktsu.dev contributors | A command-room look for Dear ImGui: orange and red on black, heavy condensed ty… |
| 2026-12-18 02:26:46 | [ktsu.ImGui.Phosphor](https://www.nuget.org/packages/ktsu.ImGui.Phosphor) | 4.0.0 | ktsu.dev contributors | A retro CRT theme and widget set for Dear ImGui, inspired by the ship computers… |
| 2026-12-18 02:26:47 | [ktsu.ImGui.Bulkhead](https://www.nuget.org/packages/ktsu.ImGui.Bulkhead) | 4.0.0 | ktsu.dev contributors | A starship-console look for Dear ImGui, inspired by LCARS-style interfaces: a b… |
| 2026-12-18 02:47:00 | [stutee](https://www.nuget.org/packages/stutee) | 1.0.0 | Stutee | A sample NuGet package created for learning purposes. |
| 2026-12-18 02:47:06 | [Shreeyalogger](https://www.nuget.org/packages/Shreeyalogger) | 1.0.0 | Shreeya | A simple logger library developed using C# and .Net. |
| 2026-12-18 02:49:54 | [HyperCodecs.Mac](https://www.nuget.org/packages/HyperCodecs.Mac) | 4.0.0 | Glenn Watson and Contributors | Audio Toolbox sound output, VideoToolbox hardware video decoding and Image I/O… |
| 2026-12-18 02:53:12 | [KarinaLogger](https://www.nuget.org/packages/KarinaLogger) | 1.0.0 | Karina Neupane | My first reusable C# logging library. |
| 2026-12-18 02:54:24 | [Immutive.StructuralView](https://www.nuget.org/packages/Immutive.StructuralView) | 0.4.0 | P-tan | Define once. View anywhere. Select, read, compare and display fields in immutab… |
| 2026-12-18 02:54:53 | [YoonDb](https://www.nuget.org/packages/YoonDb) | 0.4.0 | JungHyunY | Single-file embedded Rust knowledge graph DBMS & deterministic context compiler… |
| 2026-12-18 02:58:33 | [Tubatools.ThermalCheck](https://www.nuget.org/packages/Tubatools.ThermalCheck) | 1.0.1 | kwink | 排查 CPU 高温的常见软件原因：电源计划、最小处理器状态、睿频模式与高占用常驻程序，并支持一键修正。 |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
