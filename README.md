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

## Latest list — 2026-12-03 03:19 UTC

New packages created between 2026-12-03 02:21 UTC and 2026-12-03 03:19 UTC.

[Full CSV](data/new-nuget-packages-2026-12-03T03-19-31-873854Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-03 02:31:07 | [uTPro.Feature.UrlGuard](https://www.nuget.org/packages/uTPro.Feature.UrlGuard) | 18.0.0 | T4VN | URL Guard for Umbraco (17 and 18): manage URL redirects (exact or prefix/child… |
| 2026-12-03 02:31:32 | [Bitzsoft.Integrations.AI.Redis](https://www.nuget.org/packages/Bitzsoft.Integrations.AI.Redis) | 1.2.6 | Bitzsoft | Bitzsoft AI 套件可选分布式 Redis 状态适配器 — 基于 StackExchange.Redis 的跨节点原子轨迹蒸馏触发状态存储（Lua 原… |
| 2026-12-03 02:45:53 | [Lexicom.Cryptography.For.Maui](https://www.nuget.org/packages/Lexicom.Cryptography.For.Maui) | 11.0.4 | Alex Stroot | Adds MAUI support to the Lexicom.Cryptography package. |
| 2026-12-03 02:45:57 | [Lexicom.DependencyInjection.Primitives.For.Maui](https://www.nuget.org/packages/Lexicom.DependencyInjection.Primitives.For.Maui) | 11.0.4 | Alex Stroot | Adds MAUI support to the Lexicom.DependencyInjection.Primitives package. |
| 2026-12-03 02:46:05 | [Lexicom.Mvvm.For.Maui](https://www.nuget.org/packages/Lexicom.Mvvm.For.Maui) | 11.0.4 | Alex Stroot | Adds MAUI support to the Lexicom.Mvvm package. |
| 2026-12-03 02:46:08 | [Lexicom.Supports.Maui](https://www.nuget.org/packages/Lexicom.Supports.Maui) | 11.0.4 | Alex Stroot | The base package for all Lexicom MAUI packages. |
| 2026-12-03 02:46:11 | [Lexicom.Validation.For.Maui](https://www.nuget.org/packages/Lexicom.Validation.For.Maui) | 11.0.4 | Alex Stroot | Adds MAUI support to the Lexicom.Validation package. |
| 2026-12-03 02:48:17 | [FileScan.CoreNet8](https://www.nuget.org/packages/FileScan.CoreNet8) | 0.5.0 | Vitor Fallavena | Fail-closed upload validation for .NET: real content-type checking, bounded str… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
