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

## Latest list — 2026-12-22 06:20 UTC

New packages created between 2026-12-22 05:20 UTC and 2026-12-22 06:20 UTC.

[Full CSV](data/new-nuget-packages-2026-12-22T06-20-42-145708Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-22 05:25:18 | [AccelByte.Sdk.Api.Dshub](https://www.nuget.org/packages/AccelByte.Sdk.Api.Dshub) | 1.0.0 | AccelByte | AccelByte SDK V2 — Dshub service client. |
| 2026-12-22 05:25:47 | [AccelByte.Sdk.Api.LoginQueue](https://www.nuget.org/packages/AccelByte.Sdk.Api.LoginQueue) | 1.0.0 | AccelByte | AccelByte SDK V2 — LoginQueue service client. |
| 2026-12-22 05:26:16 | [AccelByte.Sdk.Api.Watchdog](https://www.nuget.org/packages/AccelByte.Sdk.Api.Watchdog) | 1.0.0 | AccelByte | AccelByte SDK V2 — Watchdog service client. |
| 2026-12-22 05:26:20 | [AccelByte.Sdk.Wrappers](https://www.nuget.org/packages/AccelByte.Sdk.Wrappers) | 1.0.0 | AccelByte | AccelByte SDK V2 — convenience wrapper layer. Orchestrates Core + the Iam and L… |
| 2026-12-22 05:33:37 | [Bitzsoft.Dlp.Primitives](https://www.nuget.org/packages/Bitzsoft.Dlp.Primitives) | 1.0.0 | Bitzsoft | Bitz 生态 Layer 0 零依赖敏感数据识别与脱敏原语：O(N) NonBacktracking 正则与影子折叠扫描、GB 11643/五星卡/GB 3… |
| 2026-12-22 05:33:40 | [Bitzsoft.Expressions.Ast](https://www.nuget.org/packages/Bitzsoft.Expressions.Ast) | 1.0.0 | Bitzsoft | Bitz 生态 Layer 0 零反射迭代栈表达式 AST 引擎：支持 2VL Truthy、Kleene 4VL 授权逻辑、部分求值、下推资格检查与安全中缀… |
| 2026-12-22 05:33:44 | [Bitzsoft.Runtime.Primitives](https://www.nuget.org/packages/Bitzsoft.Runtime.Primitives) | 1.0.0 | Bitzsoft | Bitz 生态 Layer 0 零依赖运行时原语：防符号链接原子写盘与双层文件锁、按键异步锁与 SingleFlight、有界流、路径与文件名守卫、安全 ZI… |
| 2026-12-22 05:33:47 | [Bitzsoft.Runtime.Primitives.Sources](https://www.nuget.org/packages/Bitzsoft.Runtime.Primitives.Sources) | 1.0.0 | Bitzsoft | Bitzsoft.Runtime.Primitives 的同源编译期内联源包（默认 internal、零运行时传递依赖），服务公开客户端 SDK 与 Rosl… |
| 2026-12-22 05:33:51 | [Bitzsoft.Security.Primitives](https://www.nuget.org/packages/Bitzsoft.Security.Primitives) | 1.0.0 | Bitzsoft | Bitz 生态 Layer 0 零依赖安全与密码学原语：常量时间内存、SSRF/CIDR/可信代理/开放重定向守卫、定长 Limb 恒时 Ed25519 签名… |
| 2026-12-22 05:33:54 | [Bitzsoft.Security.Primitives.Sources](https://www.nuget.org/packages/Bitzsoft.Security.Primitives.Sources) | 1.0.0 | Bitzsoft | Bitzsoft.Security.Primitives 的同源编译期内联源包（默认 internal、零运行时传递依赖），服务公开客户端 SDK 与 Ros… |
| 2026-12-22 05:50:25 | [Hmz.Core.Webhooks](https://www.nuget.org/packages/Hmz.Core.Webhooks) | 0.1.0 | Hmz | Scope-parameterized inbound and outbound webhooks engine for Hmz backends on EF… |
| 2026-12-22 05:56:28 | [FurmanAO.OfficeExpenses](https://www.nuget.org/packages/FurmanAO.OfficeExpenses) | 1.0.0 | Furman Artem | Расчёт остатка месячного норматива отдела и проверка лимитов внутриофисных расх… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
