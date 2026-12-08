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

## Latest list — 2026-12-08 09:20 UTC

New packages created between 2026-12-08 08:21 UTC and 2026-12-08 09:20 UTC.

[Full CSV](data/new-nuget-packages-2026-12-08T09-20-00-677081Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-08 08:22:08 | [OfdNet.Conversion](https://www.nuget.org/packages/OfdNet.Conversion) | 0.3.0 | icysky | OFD 转换：契约/预算、OFD→SVG、文本/图片→OFD、OFD→PNG/JPEG、OFD→PDF、PDF→OFD、OFD→HTML。 |
| 2026-12-08 08:25:15 | [Copaster.Folders.LocalTools.Cli](https://www.nuget.org/packages/Copaster.Folders.LocalTools.Cli) | 2026.112.108.3 | Copaster.Folders.LocalTools.C… | Package Description |
| 2026-12-08 08:41:40 | [Alex.Framework.Redis](https://www.nuget.org/packages/Alex.Framework.Redis) | 2.2.144 | Alex Lee | Alex Framework Redis缓存扩展，提供以下核心功能： Redis接入 - 基于Microsoft.Extensions.Caching.Sta… |
| 2026-12-08 08:41:53 | [Alex.Framework.NetCore.Grpc](https://www.nuget.org/packages/Alex.Framework.NetCore.Grpc) | 2.2.144 | Alex Lee | Alex ASP.NET Core gRPC 服务端基础设施，提供 AddAlexGrpc、Pack 接入、服务端拦截器与调用日志。 |
| 2026-12-08 08:43:22 | [Alex.Framework.EFCore.Oracle](https://www.nuget.org/packages/Alex.Framework.EFCore.Oracle) | 2.2.144 | Alex Lee | Oracle EFCore Provider，提供以下核心功能： Oracle接入 - 基于Oracle.EntityFrameworkCore接入Oracl… |
| 2026-12-08 08:46:04 | [LuxVision.Core](https://www.nuget.org/packages/LuxVision.Core) | 1.0.8 | LuxVision.Core | 基于 Alex.Framework 的统一视觉运行基础库。 |
| 2026-12-08 08:47:37 | [MapearAuto](https://www.nuget.org/packages/MapearAuto) | 1.0.0 | Filipe Kanitz | Biblioteca leve de mapeamento entre entidades e DTOs, sem dependências, com API… |
| 2026-12-08 08:49:00 | [DataTables.ServerSide](https://www.nuget.org/packages/DataTables.ServerSide) | 1.0.0 | DataTables.ServerSide | EF Core server-side processing for DataTables: paging, filtering, and sorting o… |
| 2026-12-08 08:54:04 | [TaskTracker.Cli](https://www.nuget.org/packages/TaskTracker.Cli) | 0.1.0 | phatngth-dev | A cross-platform .NET task tracker CLI with JSON storage, task status tracking… |
| 2026-12-08 09:05:43 | [NetJs.Microsoft.AspNetCore.Components](https://www.nuget.org/packages/NetJs.Microsoft.AspNetCore.Components) | 1.0.13 | Samson A. | Components feature for ASP.NET Core. |
| 2026-12-08 09:08:50 | [C-Sharp-V.CawdCompiler-Debug.linux-x64](https://www.nuget.org/packages/C-Sharp-V.CawdCompiler-Debug.linux-x64) | 1.1.1 | David Le Bansais | The C#V Contract Analysis With Dafny Compiler. |
| 2026-12-08 09:08:51 | [C-Sharp-V.CawdCompiler-Debug.osx-x64](https://www.nuget.org/packages/C-Sharp-V.CawdCompiler-Debug.osx-x64) | 1.1.1 | David Le Bansais | The C#V Contract Analysis With Dafny Compiler. |
| 2026-12-08 09:08:53 | [C-Sharp-V.CawdCompiler-Debug.win-x64](https://www.nuget.org/packages/C-Sharp-V.CawdCompiler-Debug.win-x64) | 1.1.1 | David Le Bansais | The C#V Contract Analysis With Dafny Compiler. |
| 2026-12-08 09:08:54 | [C-Sharp-V.CawdCompiler](https://www.nuget.org/packages/C-Sharp-V.CawdCompiler) | 1.1.1 | David Le Bansais | The C#V Contract Analysis With Dafny Compiler. |
| 2026-12-08 09:08:55 | [C-Sharp-V.CawdCompiler.linux-musl-x64](https://www.nuget.org/packages/C-Sharp-V.CawdCompiler.linux-musl-x64) | 1.1.1 | David Le Bansais | The C#V Contract Analysis With Dafny Compiler. |
| 2026-12-08 09:08:57 | [C-Sharp-V.CawdCompiler.linux-x64](https://www.nuget.org/packages/C-Sharp-V.CawdCompiler.linux-x64) | 1.1.1 | David Le Bansais | The C#V Contract Analysis With Dafny Compiler. |
| 2026-12-08 09:08:58 | [C-Sharp-V.CawdCompiler.osx-x64](https://www.nuget.org/packages/C-Sharp-V.CawdCompiler.osx-x64) | 1.1.1 | David Le Bansais | The C#V Contract Analysis With Dafny Compiler. |
| 2026-12-08 09:09:00 | [C-Sharp-V.CawdCompiler.win-x64](https://www.nuget.org/packages/C-Sharp-V.CawdCompiler.win-x64) | 1.1.1 | David Le Bansais | The C#V Contract Analysis With Dafny Compiler. |
| 2026-12-08 09:10:21 | [BHaeussermann.MyPackage](https://www.nuget.org/packages/BHaeussermann.MyPackage) | 1.0.0 | BHaeussermann.MyPackage | Package Description |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
