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

## Latest list — 2026-12-17 08:19 UTC

New packages created between 2026-12-17 07:22 UTC and 2026-12-17 08:19 UTC.

[Full CSV](data/new-nuget-packages-2026-12-17T08-19-57-993118Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-17 07:28:12 | [AntDesignWpf](https://www.nuget.org/packages/AntDesignWpf) | 1.0.1 | limin | WPF 版 Ant Design 组件库：114 个可运行控件，覆盖通用、布局、导航、数据录入、数据展示、反馈、其他、图表、仪表九大类，全部自绘渲染，无第三方… |
| 2026-12-17 07:36:44 | [Lukdrasil.Outcome](https://www.nuget.org/packages/Lukdrasil.Outcome) | 0.0.1 | Lukáš Drábek | Result and Error types for .NET 11 as C# unions. Return a value or an error; a… |
| 2026-12-17 07:53:04 | [SymFSM](https://www.nuget.org/packages/SymFSM) | 1.0.0 | Arkhipov Vladimir | Ultra-fast .NET library for analyzing finite automata and transition graphs: bi… |
| 2026-12-17 08:03:53 | [Fos.TOPdesk](https://www.nuget.org/packages/Fos.TOPdesk) | 0.1.0 | Birk Føste | PowerShell cmdlets and a .NET client to work with your TOPdesk's data - inciden… |
| 2026-12-17 08:07:50 | [Tedd.Commodore.Audio.NAudio](https://www.nuget.org/packages/Tedd.Commodore.Audio.NAudio) | 0.1.82 | Tedd Hansen | NAudio audio output sinks (WASAPI and WaveOutEvent) implementing IAudioSink for… |
| 2026-12-17 08:07:51 | [Tedd.Commodore.Video.Sdl](https://www.nuget.org/packages/Tedd.Commodore.Video.Sdl) | 0.1.82 | Tedd Hansen | Cross-platform SDL2 (Silk.NET.SDL) streaming texture video sink (IVideoSink) fo… |
| 2026-12-17 08:07:53 | [Tedd.Commodore.Video.Avalonia](https://www.nuget.org/packages/Tedd.Commodore.Video.Avalonia) | 0.1.82 | Tedd Hansen | Avalonia UI video sink (WriteableBitmap) and ready-to-use CommodoreView control… |
| 2026-12-17 08:07:54 | [Tedd.Commodore.C128Compiler.Cli](https://www.nuget.org/packages/Tedd.Commodore.C128Compiler.Cli) | 0.1.82 | Tedd Hansen | Command-line Commodore 128 and Commodore 64 (MOS 8502/6510) C#/Java/C-like opti… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
