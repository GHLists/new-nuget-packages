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

## Latest list — 2026-12-04 03:22 UTC

New packages created between 2026-12-04 02:18 UTC and 2026-12-04 03:22 UTC.

[Full CSV](data/new-nuget-packages-2026-12-04T03-22-06-396208Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-04 02:18:56 | [ZhileTime.Hope.AIAgentManagement.Installer](https://www.nuget.org/packages/ZhileTime.Hope.AIAgentManagement.Installer) | 13.1.0 | ZhileTime | HOPE modular application framework package: ZhileTime.Hope.AIAgentManagement.In… |
| 2026-12-04 02:21:26 | [ZhileTime.ClientSimulation.Installer](https://www.nuget.org/packages/ZhileTime.ClientSimulation.Installer) | 13.1.0 | ZhileTime | HOPE modular application framework package: ZhileTime.ClientSimulation.Installe… |
| 2026-12-04 02:36:59 | [Universal.Operative.Sdk.Twilio](https://www.nuget.org/packages/Universal.Operative.Sdk.Twilio) | 1.0.0 | Andrew Ong | General Twilio REST API tool for Universal.Operative.Sdk, using host-managed cr… |
| 2026-12-04 02:40:54 | [Sanv.NET.Core](https://www.nuget.org/packages/Sanv.NET.Core) | 1.0.0 | SanvTech | Sanv.NET 框架核心库，包含系统管理、认证授权、缓存、日志、文件、作业调度等基础能力。 |
| 2026-12-04 02:41:10 | [DZen.MLDsa](https://www.nuget.org/packages/DZen.MLDsa) | 1.0.0 | Joe Dluzen | Managed implementation of FIPS 204 ML-DSA signatures with scalar and optional x… |
| 2026-12-04 02:53:14 | [Neodraft.Sdk](https://www.nuget.org/packages/Neodraft.Sdk) | 0.1.0 | Neodraft-Dev | Public API for building Neodraft Doodles (libraries) and Buckrams (plugins). |
| 2026-12-04 02:58:42 | [DotNetDesk.Core](https://www.nuget.org/packages/DotNetDesk.Core) | 1.0.0 | DotNetDesk contributors | Managed RDP and VNC client stack for .NET 10. Bouncy Castle TLS, SimdSkia pixel… |
| 2026-12-04 02:59:13 | [Core.CAT240](https://www.nuget.org/packages/Core.CAT240) | 6.12.4 | XXXSS | Core.CAT240 Asterix-Cat240 协议解析类库 |
| 2026-12-04 03:15:08 | [bottlenoselabs.Assetyard.Models3D.Blender](https://www.nuget.org/packages/bottlenoselabs.Assetyard.Models3D.Blender) | 26.12.0 | bottlenoselabs | Describe 3D models in C#: meshes, materials, skeletons, animations and Blender'… |
| 2026-12-04 03:15:13 | [bottlenoselabs.Sdk.Library](https://www.nuget.org/packages/bottlenoselabs.Sdk.Library) | 26.12.0 | bottlenoselabs | The MSBuild SDK for C# libraries at Bottlenose Labs, checked to work in apps co… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
