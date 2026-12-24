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

## Latest list — 2026-12-24 05:22 UTC

New packages created between 2026-12-24 04:20 UTC and 2026-12-24 05:22 UTC.

[Full CSV](data/new-nuget-packages-2026-12-24T05-22-09-365644Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-24 04:29:23 | [Flare.AutoInstrumentation.Profiler](https://www.nuget.org/packages/Flare.AutoInstrumentation.Profiler) | 0.1.0 | Amin Parsa | OpenTelemetry .NET Automatic Instrumentation plugin that sends continuous-profi… |
| 2026-12-24 04:32:04 | [LaunchAtLogin](https://www.nuget.org/packages/LaunchAtLogin) | 0.2.0 | LaunchAtLogin | Launches a Windows app at login, and respects the user turning it off in Task M… |
| 2026-12-24 04:32:05 | [LaunchAtLogin.Velopack](https://www.nuget.org/packages/LaunchAtLogin.Velopack) | 0.2.0 | LaunchAtLogin.Velopack | Keeps a Velopack app in Windows' startup apps across installs, updates and unin… |
| 2026-12-24 04:34:09 | [Webority.Seo.Ai](https://www.nuget.org/packages/Webority.Seo.Ai) | 0.42.0 | Webority Technologies | The weekly SEO loops over the evidence of Webority.Seo.Collector: page titles a… |
| 2026-12-24 04:36:06 | [ImFineUI.Wpf](https://www.nuget.org/packages/ImFineUI.Wpf) | 1.0.0 | ImFineUI | ImFine UI 的 WPF 实现：安然 Serene 设计语言。4 套品牌色 × 明暗 × 3 档密度运行时切换，40+ 个 F 前缀控件（表格虚拟化、对… |
| 2026-12-24 04:38:02 | [ImFineUI.Avalonia](https://www.nuget.org/packages/ImFineUI.Avalonia) | 1.0.0 | ImFineUI | ImFine UI 的 Avalonia 实现：安然 Serene 设计语言。4 套品牌色 × 明暗 × 3 档密度运行时切换，40+ 个 F 前缀控件（表格… |
| 2026-12-24 04:56:53 | [RecursiveAI.OneSsh](https://www.nuget.org/packages/RecursiveAI.OneSsh) | 1.0.0 | Recursive AI, LLC | An SSH client and server for .NET. Run commands, open shells, forward ports and… |
| 2026-12-24 04:56:53 | [RecursiveAI.OneSsh.Cli](https://www.nuget.org/packages/RecursiveAI.OneSsh.Cli) | 1.0.0 | Recursive AI, LLC | The onessh command-line tool: an SSH client used like ssh, scp and ssh-keyscan,… |
| 2026-12-24 04:56:54 | [RecursiveAI.OneSsh.AspNetCore](https://www.nuget.org/packages/RecursiveAI.OneSsh.AspNetCore) | 1.0.0 | Recursive AI, LLC | Serves SSH connections from Kestrel, through a ConnectionHandler over a OneSsh… |
| 2026-12-24 04:56:54 | [RecursiveAI.OneSsh.Hosting](https://www.nuget.org/packages/RecursiveAI.OneSsh.Hosting) | 1.0.0 | Recursive AI, LLC | Runs a OneSsh SSH server under the .NET generic host: started, drained and logg… |
| 2026-12-24 04:58:42 | [RecursiveAI.OneEcma.TypeScript](https://www.nuget.org/packages/RecursiveAI.OneEcma.TypeScript) | 1.5.0 | Recursive AI, LLC | Run TypeScript from .NET, in pure C#, with no Node and no JavaScript build step… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
