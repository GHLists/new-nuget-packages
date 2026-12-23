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

## Latest list — 2026-12-23 02:22 UTC

New packages created between 2026-12-23 01:20 UTC and 2026-12-23 02:22 UTC.

[Full CSV](data/new-nuget-packages-2026-12-23T02-22-15-248359Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-23 01:25:06 | [BlazorLoom](https://www.nuget.org/packages/BlazorLoom) | 0.3.1 | Jason Taylor | C# compiled to plain JavaScript: runtime, view source generator, subset analyze… |
| 2026-12-23 01:30:03 | [Canonique.Tazel.Portal.ModulesProtocol](https://www.nuget.org/packages/Canonique.Tazel.Portal.ModulesProtocol) | 0.8.0 | Canonique | Client library and JSON protocol contracts for Tazel Portal Modules: module ind… |
| 2026-12-23 01:30:03 | [Canonique.Tazel.PluginApi](https://www.nuget.org/packages/Canonique.Tazel.PluginApi) | 0.8.0 | Canonique | The API of Tazel plugins: a plugin, and the build steps it adds to BUILD.csx fi… |
| 2026-12-23 01:30:04 | [Canonique.Tazel.Portal.PluginsProtocol](https://www.nuget.org/packages/Canonique.Tazel.Portal.PluginsProtocol) | 0.8.0 | Canonique | Client library and JSON protocol contracts for Tazel Portal Plugins: plugin ind… |
| 2026-12-23 01:30:04 | [Canonique.Tazel.Packaging](https://www.nuget.org/packages/Canonique.Tazel.Packaging) | 0.8.0 | Canonique | Tazel packages: their identity, reproducible .tazel.tar.xz archives and safe un… |
| 2026-12-23 01:30:05 | [Canonique.Tazel.Dsl](https://www.nuget.org/packages/Canonique.Tazel.Dsl) | 0.8.0 | Canonique | The types MODULE.csx and BUILD.csx files of Tazel are written against. |
| 2026-12-23 01:30:05 | [Canonique.Tazel.PluginTemplates](https://www.nuget.org/packages/Canonique.Tazel.PluginTemplates) | 0.8.0 | Canonique | dotnet new tazel-plugin: a Tazel plugin with a build step. |
| 2026-12-23 01:30:06 | [Canonique.Tazel.PluginSdk](https://www.nuget.org/packages/Canonique.Tazel.PluginSdk) | 0.8.0 | Canonique | The MSBuild project SDK of Tazel plugins: it references the plugin API, checks… |
| 2026-12-23 01:31:14 | [Soenneker.Utils.BasicAuthentication](https://www.nuget.org/packages/Soenneker.Utils.BasicAuthentication) | 11.0.1 | Jake Soenneker | HTTP Basic authentication header construction |
| 2026-12-23 01:31:18 | [Soenneker.Gen.Razor.ImageOptimizer.Core](https://www.nuget.org/packages/Soenneker.Gen.Razor.ImageOptimizer.Core) | 11.0.1 | Jake Soenneker | Shared Razor image optimizer generator utilities |
| 2026-12-23 01:31:22 | [Soenneker.Extensions.HttpHeaders](https://www.nuget.org/packages/Soenneker.Extensions.HttpHeaders) | 11.0.2 | Jake Soenneker | Extensions for copying HTTP headers safely |
| 2026-12-23 01:31:29 | [Soenneker.Utils.JsonPointers](https://www.nuget.org/packages/Soenneker.Utils.JsonPointers) | 11.0.1 | Jake Soenneker | JSON Pointer token escaping, decoding and path construction |
| 2026-12-23 01:31:43 | [Soenneker.Runners.Hosting](https://www.nuget.org/packages/Soenneker.Runners.Hosting) | 11.0.1 | Jake Soenneker | Shared hosting and lifecycle support for console runners |
| 2026-12-23 01:45:48 | [Cratis.Screenplay.Generation.DotNet.Conformance](https://www.nuget.org/packages/Cratis.Screenplay.Generation.DotNet.Conformance) | 0.46.0 | Cratis | Fixture-based conformance checks for Cratis Screenplay source adapters |
| 2026-12-23 01:50:37 | [BngrPacket](https://www.nuget.org/packages/BngrPacket) | 0.1.1 | Roan Angerer | A lightweight, extensible C# library for structured packet serialization, deser… |
| 2026-12-23 01:50:46 | [G.Merchant.Meslib](https://www.nuget.org/packages/G.Merchant.Meslib) | 1.0.0 | GWJTECH | MES 商户公共库与商户实现整体包，用于旧版自动线程序 |
| 2026-12-23 01:53:41 | [AioMcp.Plugins.CodeIntelligence.TypeScript](https://www.nuget.org/packages/AioMcp.Plugins.CodeIntelligence.TypeScript) | 1.0.0 | aio-mcp | TypeScript language module and engineering skills for AIO Code Intelligence: sy… |
| 2026-12-23 01:58:07 | [Jaunt.Jit](https://www.nuget.org/packages/Jaunt.Jit) | 1.0.6 | AIDotNet | Jaunt.Jit: opt-in tiered IL JIT compiler (Baseline, Type-Specialized Optimizing… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
