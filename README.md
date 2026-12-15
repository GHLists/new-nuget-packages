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

## Latest list — 2026-12-15 08:21 UTC

New packages created between 2026-12-15 07:21 UTC and 2026-12-15 08:21 UTC.

[Full CSV](data/new-nuget-packages-2026-12-15T08-21-57-661949Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-15 07:27:19 | [ZhEaIsNsAaBn.Serilog.BasicLog](https://www.nuget.org/packages/ZhEaIsNsAaBn.Serilog.BasicLog) | 0.9.0 | Hassan Ragai | Lean Serilog registration for ASP.NET Core with a fluent builder: bootstrap log… |
| 2026-12-15 07:27:21 | [ZhEaIsNsAaBn.OpenAPI.Basics](https://www.nuget.org/packages/ZhEaIsNsAaBn.OpenAPI.Basics) | 0.9.0 | Hassan Ragai | OpenAPI basics for ASP.NET Core on the native Microsoft.AspNetCore.OpenApi gene… |
| 2026-12-15 07:27:23 | [ZhEaIsNsAaBn.Domain](https://www.nuget.org/packages/ZhEaIsNsAaBn.Domain) | 0.9.0 | Hassan Ragai | Entity contracts for .NET: base, audit, soft-delete and status interfaces with… |
| 2026-12-15 07:29:44 | [Aprillz.MewUI.Framebuffer](https://www.nuget.org/packages/Aprillz.MewUI.Framebuffer) | 0.23.0 | Aprillz | MewUI metapackage for the Linux framebuffer - includes Core, the framebuffer pl… |
| 2026-12-15 07:33:52 | [Fishwork.UnityRoslyn](https://www.nuget.org/packages/Fishwork.UnityRoslyn) | 0.1.0 | 猫咪红茶 | Fishwork Unity Roslyn 源生成器公共基础设施：代码写入器、符号读取、诊断与增量管线、字面量/标识符/符号扩展等通用能力，以源码文件形式随消… |
| 2026-12-15 07:42:15 | [VideoApp](https://www.nuget.org/packages/VideoApp) | 1.0.0 | VideoApp | Package Description |
| 2026-12-15 07:46:55 | [MartinsDi](https://www.nuget.org/packages/MartinsDi) | 1.0.0 | Martin R. Han | Unconventional light-weight C# dependency injection framework facilitated by so… |
| 2026-12-15 07:47:09 | [Packld](https://www.nuget.org/packages/Packld) | 0.1.4 | Summpot | Compress .NET Native AOT executables and shared libraries during linking. Inclu… |
| 2026-12-15 07:55:36 | [GISEye.Toolset.Templates](https://www.nuget.org/packages/GISEye.Toolset.Templates) | 0.10.0 | JDHui | dotnet new templates for GISEye toolsets. |
| 2026-12-15 07:58:03 | [Mediana.Containers.Mxf](https://www.nuget.org/packages/Mediana.Containers.Mxf) | 0.1.93 | Vadim Belov | Managed multimedia building blocks for .NET. |
| 2026-12-15 08:05:11 | [PowerPrompt.win-x64](https://www.nuget.org/packages/PowerPrompt.win-x64) | 1.0.0 | Stefan Greve | Renders the PowerShell prompt of profile.ps1 as a native executable that reads… |
| 2026-12-15 08:05:12 | [PowerPrompt.linux-x64](https://www.nuget.org/packages/PowerPrompt.linux-x64) | 1.0.0 | Stefan Greve | Renders the PowerShell prompt of profile.ps1 as a native executable that reads… |
| 2026-12-15 08:05:14 | [PowerPrompt.osx-arm64](https://www.nuget.org/packages/PowerPrompt.osx-arm64) | 1.0.0 | Stefan Greve | Renders the PowerShell prompt of profile.ps1 as a native executable that reads… |
| 2026-12-15 08:05:16 | [PowerPrompt](https://www.nuget.org/packages/PowerPrompt) | 1.0.0 | Stefan Greve | Renders the PowerShell prompt of profile.ps1 as a native executable that reads… |
| 2026-12-15 08:07:25 | [Rezvov.MathTools](https://www.nuget.org/packages/Rezvov.MathTools) | 1.0.0 | Miron Rezvov | Simple mathematical operations library |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
