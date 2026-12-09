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

## Latest list — 2026-12-09 08:22 UTC

New packages created between 2026-12-09 07:19 UTC and 2026-12-09 08:22 UTC.

[Full CSV](data/new-nuget-packages-2026-12-09T08-22-17-739263Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-09 07:29:50 | [CoinLore.CryptoApi](https://www.nuget.org/packages/CoinLore.CryptoApi) | 1.0.0 | CoinLore | Free cryptocurrency API for C# and .NET. Live crypto prices, historical OHLCV,… |
| 2026-12-09 07:33:46 | [AwAUI.Canvas2D](https://www.nuget.org/packages/AwAUI.Canvas2D) | 0.1.5 | AwAUI | Pure-C# HTML5 Canvas 2D / ZRender adapter layer for AwAUI. |
| 2026-12-09 07:36:23 | [ParoIT.BrotliSharpLib](https://www.nuget.org/packages/ParoIT.BrotliSharpLib) | 0.4.0 | master131,paro IT GmbH | Brotli decoder (RFC 7932) in managed C# for .NET Framework 4.6.2 and later, whi… |
| 2026-12-09 07:39:20 | [PowerForge.Signing](https://www.nuget.org/packages/PowerForge.Signing) | 3.0.203 | Przemyslaw Klys | Code-signing certificate selection, signing scheduling and signed payload evide… |
| 2026-12-09 07:39:39 | [PowerForge.Compiler.Contracts](https://www.nuget.org/packages/PowerForge.Compiler.Contracts) | 3.0.203 | Przemyslaw Klys | PowerShell compiler models, configuration, diagnostics and provider package con… |
| 2026-12-09 07:41:13 | [PowerForge.DotNet](https://www.nuget.org/packages/PowerForge.DotNet) | 3.0.203 | Przemyslaw Klys | .NET publishing for the PowerForge packages: the dotnet publish pipeline, repos… |
| 2026-12-09 07:41:34 | [PowerForge.Apple](https://www.nuget.org/packages/PowerForge.Apple) | 3.0.203 | Przemyslaw Klys | Apple app release automation for the PowerForge packages: Xcode archives, notar… |
| 2026-12-09 07:41:57 | [PowerForge.Integrations](https://www.nuget.org/packages/PowerForge.Integrations) | 3.0.203 | Przemyslaw Klys | GitHub housekeeping, sponsor recognition, repository content and Home Assistant… |
| 2026-12-09 07:42:16 | [PowerForge.Release](https://www.nuget.org/packages/PowerForge.Release) | 3.0.203 | Przemyslaw Klys | Unified release service, project build and publish workflows, tool releases, re… |
| 2026-12-09 07:47:11 | [CoreFrameWebAPI.Abstractions](https://www.nuget.org/packages/CoreFrameWebAPI.Abstractions) | 1.0.0 | CoreFrame | CoreFrameWebAPI 契约包：数据访问接口、统一返回模型、分页查询基类、配置契约与枚举。业务项目仅引用本包即可编写服务与单测。 |
| 2026-12-09 07:47:13 | [CoreFrameWebAPI.AspNetCore](https://www.nuget.org/packages/CoreFrameWebAPI.AspNetCore) | 1.0.0 | CoreFrame | CoreFrameWebAPI 宿主装配包：SqlSugar 数据访问实现、JWT 鉴权与权限策略、Swagger 文档、请求上下文与中间件。ASP.NET… |
| 2026-12-09 07:47:16 | [CoreFrameWebAPI.Core](https://www.nuget.org/packages/CoreFrameWebAPI.Core) | 1.0.0 | CoreFrame | CoreFrameWebAPI 基座包：配置读取、JSON 序列化、文件日志、HTTP 客户端与通用转换工具。不依赖 ASP.NET Core，可用于任何 .… |
| 2026-12-09 07:48:08 | [RunicArtifex.Translations](https://www.nuget.org/packages/RunicArtifex.Translations) | 0.17.0 | RunicArtifex | Runtime contracts for compiled Runic Translations. |
| 2026-12-09 07:48:10 | [RunicArtifex.Translations.Build](https://www.nuget.org/packages/RunicArtifex.Translations.Build) | 0.17.0 | RunicArtifex | Deterministic MSBuild integration for RunicArtifex.Translations translation art… |
| 2026-12-09 07:48:14 | [RunicArtifex.Translations.Tooling](https://www.nuget.org/packages/RunicArtifex.Translations.Tooling) | 0.17.0 | RunicArtifex | MF2 compiler, interchange, and transactional authoring facade for Runic Transla… |
| 2026-12-09 07:48:17 | [RunicArtifex.Translations.Templates](https://www.nuget.org/packages/RunicArtifex.Translations.Templates) | 0.17.0 | RunicArtifex | .NET project and item templates for Runic Translations. |
| 2026-12-09 07:48:18 | [RunicArtifex.Translations.Tool](https://www.nuget.org/packages/RunicArtifex.Translations.Tool) | 0.17.0 | RunicArtifex | Deterministic validation and generation tool for Runic Translations. |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
