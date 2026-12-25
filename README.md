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

## Latest list — 2026-12-25 02:23 UTC

New packages created between 2026-12-25 01:20 UTC and 2026-12-25 02:23 UTC.

[Full CSV](data/new-nuget-packages-2026-12-25T02-23-05-848702Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-25 01:23:56 | [AotValidation.DependencyInjection](https://www.nuget.org/packages/AotValidation.DependencyInjection) | 0.3.1 | AotValidation Contributors | Reflection-free, Native AOT-compatible Dependency Injection registration extens… |
| 2026-12-25 01:23:56 | [Ethan.OpcUaHelper](https://www.nuget.org/packages/Ethan.OpcUaHelper) | 1.0.0 | Ethan | 基于 OPC Foundation UA-.NETStandard 2.0.2 的轻量 OPC UA 客户端封装，提供连接、自动重连与节点读写。 |
| 2026-12-25 01:29:56 | [Soenneker.Bradix.Gen.Registrations](https://www.nuget.org/packages/Soenneker.Bradix.Gen.Registrations) | 11.0.1 | Jake Soenneker | Generates dependency injection registrations for the Bradix components used in… |
| 2026-12-25 01:33:55 | [Pug.Authorized.Abstractions](https://www.nuget.org/packages/Pug.Authorized.Abstractions) | 2.0.0 | Pug.Authorized.Abstractions | Package Description |
| 2026-12-25 01:33:58 | [Pug.Authorized.Data.Abstractions](https://www.nuget.org/packages/Pug.Authorized.Data.Abstractions) | 2.0.0 | Pug.Authorized.Data.Abstracti… | Package Description |
| 2026-12-25 01:34:06 | [Pug.Authorized.Data.PostgreSql.AdoNet](https://www.nuget.org/packages/Pug.Authorized.Data.PostgreSql.AdoNet) | 2.0.0 | Pug.Authorized.Data.PostgreSq… | Package Description |
| 2026-12-25 01:34:10 | [Pug.Authorized.Data.PostgreSql.Dapper](https://www.nuget.org/packages/Pug.Authorized.Data.PostgreSql.Dapper) | 2.0.0 | Pug.Authorized.Data.PostgreSq… | Package Description |
| 2026-12-25 01:35:49 | [MapleStory.OpenAPI.Rust](https://www.nuget.org/packages/MapleStory.OpenAPI.Rust) | 0.2.0 | nanpuhaha | High-performance .NET bindings for NEXON MapleStory OpenAPI, powered by Rust |
| 2026-12-25 01:51:51 | [ZrhServiceDiscovery](https://www.nuget.org/packages/ZrhServiceDiscovery) | 1.0.1 | zrh | Package Description |
| 2026-12-25 02:12:33 | [Wem.Mistral.SDK](https://www.nuget.org/packages/Wem.Mistral.SDK) | 2.4.0 | Grant Hamm, WEM No-Code | A C# / .NET library to use with Mistral's API. Supports Streaming, Embedding, S… |
| 2026-12-25 02:15:06 | [NetWasm.Extensions.DependencyInjection.Abstractions](https://www.nuget.org/packages/NetWasm.Extensions.DependencyInjection.Abstractions) | 0.18.0 | Zion Sati | Dependency-injection contracts for NetWasm and .NET, activated by source-genera… |
| 2026-12-25 02:15:08 | [NetWasm.Extensions.DependencyInjection](https://www.nuget.org/packages/NetWasm.Extensions.DependencyInjection) | 0.18.0 | Zion Sati | A dependency-injection container for NetWasm and .NET, activated by source-gene… |
| 2026-12-25 02:15:08 | [NetWasm.Extensions.Logging.Abstractions](https://www.nuget.org/packages/NetWasm.Extensions.Logging.Abstractions) | 0.18.0 | Zion Sati | Logging contracts for NetWasm and .NET, with the LoggerMessage source generator… |
| 2026-12-25 02:15:11 | [NetWasm.Extensions.Options](https://www.nuget.org/packages/NetWasm.Extensions.Options) | 0.18.0 | Zion Sati | Options for NetWasm and .NET: the NetWasm port of Microsoft.Extensions.Options… |
| 2026-12-25 02:15:13 | [NetWasm.Extensions.Logging](https://www.nuget.org/packages/NetWasm.Extensions.Logging) | 0.18.0 | Zion Sati | Logging for NetWasm and .NET: the NetWasm port of Microsoft.Extensions.Logging… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
