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

## Latest list — 2026-11-29 23:19 UTC

New packages created between 2026-11-29 22:20 UTC and 2026-11-29 23:19 UTC.

[Full CSV](data/new-nuget-packages-2026-11-29T23-19-44-826885Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-11-29 22:36:10 | [EigenScope.Sdk](https://www.nuget.org/packages/EigenScope.Sdk) | 0.2.19 | Aikhomu L F Okoedion,Guardian… | Fail-closed .NET 8 enterprise client for EigenScope OrthoCore Internal (/v1/dec… |
| 2026-11-29 22:37:20 | [EigenScope.SemanticKernel](https://www.nuget.org/packages/EigenScope.SemanticKernel) | 0.2.19 | Aikhomu L F Okoedion,Guardian… | Fail-closed .NET 8 two-axis (SIR + instruction-intent) RAG retrieval filter for… |
| 2026-11-29 22:42:18 | [Bardiya.Map](https://www.nuget.org/packages/Bardiya.Map) | 0.1.0 | Bardiya Map | Official Bardiya Map SDK for .NET: Places, Geocoding, Directions, Matrix, Track… |
| 2026-11-29 22:42:28 | [Sufficit.Graphics.WebGpu.Native](https://www.nuget.org/packages/Sufficit.Graphics.WebGpu.Native) | 1.0.46 | Sufficit | Native desktop executor for the Sufficit.Graphics WebGPU renderer: replays the… |
| 2026-11-29 22:45:06 | [Sufficit.Graphics.Formats.Gltf.Draco](https://www.nuget.org/packages/Sufficit.Graphics.Formats.Gltf.Draco) | 1.0.46 | Sufficit | KHR_draco_mesh_compression decoder for Sufficit.Graphics.Formats.Gltf: a pure C… |
| 2026-11-29 22:45:08 | [Sufficit.Graphics.Formats.Blender](https://www.nuget.org/packages/Sufficit.Graphics.Formats.Blender) | 1.0.46 | Sufficit | Offline FBX and USD (usd, usda, usdc, usdz) import for Sufficit.Graphics: runs… |
| 2026-11-29 22:50:34 | [Dashkora.AspNetCore](https://www.nuget.org/packages/Dashkora.AspNetCore) | 0.0.1-beta | Dashkora | Dashkora ASP.NET Core components: HTTP endpoints (app.MapDashkora), designer an… |
| 2026-11-29 22:52:51 | [Dashkora.Core](https://www.nuget.org/packages/Dashkora.Core) | 0.0.1-beta | Dashkora | Dashkora reporting engine: report definition models, query compilers, element t… |
| 2026-11-29 22:53:06 | [BehaviorLock.StackExchangeRedis](https://www.nuget.org/packages/BehaviorLock.StackExchangeRedis) | 0.3.0 | Vadim Albarov | BehaviorLock for StackExchange.Redis. Records the Redis commands and key shapes… |
| 2026-11-29 22:53:17 | [BehaviorLock.Tool](https://www.nuget.org/packages/BehaviorLock.Tool) | 0.3.0 | Vadim Albarov | Command line tool for BehaviorLock profiles. Turns the outbound calls of a prof… |
| 2026-11-29 22:53:40 | [Dashkora.PostgreSql](https://www.nuget.org/packages/Dashkora.PostgreSql) | 0.0.1-beta | Dashkora | Dashkora PostgreSQL provider: SQL dialect, read-only query executor (Npgsql) an… |
| 2026-11-29 22:53:49 | [Dashkora.SqlServer](https://www.nuget.org/packages/Dashkora.SqlServer) | 0.0.1-beta | Dashkora | Dashkora SQL Server provider: SQL dialect, read-only query executor (Microsoft.… |
| 2026-11-29 22:58:40 | [F4Forge.Net](https://www.nuget.org/packages/F4Forge.Net) | 0.4.1 | F4Forge contributors | Managed SDK for writing C# Fallout 4 plugins for the F4Forge F4SE host. |
| 2026-11-29 23:07:44 | [Terminal.Gui.Elminal](https://www.nuget.org/packages/Terminal.Gui.Elminal) | 3.0.0 | Amine Mejaouel | An Elmish wrapper around Terminal.Gui with a typed, Feliz-style view DSL and re… |
| 2026-11-29 23:09:22 | [akilin.Utils.Bootstrap](https://www.nuget.org/packages/akilin.Utils.Bootstrap) | 14.0.0 | akilin | Package Description |
| 2026-11-29 23:09:25 | [akilin.Utils.Testing](https://www.nuget.org/packages/akilin.Utils.Testing) | 14.0.0 | akilin | Package Description |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
