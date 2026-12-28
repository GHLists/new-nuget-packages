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

## Latest list — 2026-12-28 10:21 UTC

New packages created between 2026-12-28 09:19 UTC and 2026-12-28 10:21 UTC.

[Full CSV](data/new-nuget-packages-2026-12-28T10-21-06-361824Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-28 09:19:45 | [Chd.Mediator.Roslyn](https://www.nuget.org/packages/Chd.Mediator.Roslyn) | 10.0.1 | Mehmet Yoldaş | Chd (Cleverly Handle Difficulty) packages are easy to use. Mediator for command… |
| 2026-12-28 09:27:20 | [Fuaran.Verify](https://www.nuget.org/packages/Fuaran.Verify) | 0.1.0 | Andrew J. Willshire | Read-only cold DSSE v1 and in-toto Statement v1 Evidence Pack verifier library,… |
| 2026-12-28 09:27:21 | [Fuaran.Verify.Cli](https://www.nuget.org/packages/Fuaran.Verify.Cli) | 0.1.0 | Andrew J. Willshire | Standalone cold DSSE v1 and in-toto Statement v1 Evidence Pack verifier CLI. |
| 2026-12-28 09:33:44 | [Vizerunok.linux-x64](https://www.nuget.org/packages/Vizerunok.linux-x64) | 0.3.0 | ManagedCode | Draw Ukrainian folk patterns and badges from names, with a story for every SVG. |
| 2026-12-28 09:33:46 | [Vizerunok.linux-arm64](https://www.nuget.org/packages/Vizerunok.linux-arm64) | 0.3.0 | ManagedCode | Draw Ukrainian folk patterns and badges from names, with a story for every SVG. |
| 2026-12-28 09:33:48 | [Vizerunok.osx-arm64](https://www.nuget.org/packages/Vizerunok.osx-arm64) | 0.3.0 | ManagedCode | Draw Ukrainian folk patterns and badges from names, with a story for every SVG. |
| 2026-12-28 09:33:49 | [Vizerunok.osx-x64](https://www.nuget.org/packages/Vizerunok.osx-x64) | 0.3.0 | ManagedCode | Draw Ukrainian folk patterns and badges from names, with a story for every SVG. |
| 2026-12-28 09:33:51 | [Vizerunok.win-x64](https://www.nuget.org/packages/Vizerunok.win-x64) | 0.3.0 | ManagedCode | Draw Ukrainian folk patterns and badges from names, with a story for every SVG. |
| 2026-12-28 09:33:53 | [Vizerunok.win-arm64](https://www.nuget.org/packages/Vizerunok.win-arm64) | 0.3.0 | ManagedCode | Draw Ukrainian folk patterns and badges from names, with a story for every SVG. |
| 2026-12-28 09:33:54 | [Vizerunok.any](https://www.nuget.org/packages/Vizerunok.any) | 0.3.0 | ManagedCode | Draw Ukrainian folk patterns and badges from names, with a story for every SVG. |
| 2026-12-28 09:35:07 | [Irihi.Iconica.Lucide](https://www.nuget.org/packages/Irihi.Iconica.Lucide) | 1.0.0 | IRIHI Technology Co., Ltd. 上海… | Package Description |
| 2026-12-28 09:36:26 | [ZL.Push.Core](https://www.nuget.org/packages/ZL.Push.Core) | 3.3.3 | UseThink | 通用 PLC 值变化/快照推送核心库：按 XML 或程序化设备配置启动 ZL.IotEngine 采集，输出 UTF-8 JSON 变化帧与定时设备快照帧；不… |
| 2026-12-28 09:36:37 | [ZL.Push.Server](https://www.nuget.org/packages/ZL.Push.Server) | 3.3.3 | UseThink | ZL.Push 独立服务端：加载 XML 设备/点表，经 ZL.Push.Core 采集并推送 UTF-8 JSON 变化帧/设备快照帧到本地 WebSock… |
| 2026-12-28 09:55:24 | [my-data-tui](https://www.nuget.org/packages/my-data-tui) | 0.3.0 | Roger Weiss | Fast multi-dialect SQL TUI (PostgreSQL & SQLite) with lock-free FK-aware JOIN a… |
| 2026-12-28 09:55:26 | [my-data-cli](https://www.nuget.org/packages/my-data-cli) | 0.3.0 | Roger Weiss | Headless multi-dialect SQL CLI (PostgreSQL & SQLite) with FK-aware JOIN complet… |
| 2026-12-28 10:04:48 | [EricksonLopez.Mediator.Caching](https://www.nuget.org/packages/EricksonLopez.Mediator.Caching) | 3.0.0 | Erickson Lopez | Query caching and cache invalidation pipeline behaviors for EricksonLopez.Media… |
| 2026-12-28 10:05:58 | [Flare.Components.Canvas](https://www.nuget.org/packages/Flare.Components.Canvas) | 0.75.0 | FrigaT | Flare canvas data grid for the Flare Blazor component library: a virtualized fl… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
