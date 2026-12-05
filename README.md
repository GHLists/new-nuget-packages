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

## Latest list — 2026-12-05 11:21 UTC

New packages created between 2026-12-05 10:19 UTC and 2026-12-05 11:21 UTC.

[Full CSV](data/new-nuget-packages-2026-12-05T11-21-13-712506Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-05 10:20:20 | [C-Sharp-V.StrykerTools](https://www.nuget.org/packages/C-Sharp-V.StrykerTools) | 1.3.1 | David Le Bansais | Source-only extensions that prevent undue mutations by Stryker. |
| 2026-12-05 10:28:36 | [Vane.Mapper](https://www.nuget.org/packages/Vane.Mapper) | 1.0.0 | wqs_486 | 轻量高性能对象映射运行时（object mapper）。基于表达式树编译与按类型对缓存委托，零外部依赖，支持 net8.0/net10.0；编译期源生成器位于… |
| 2026-12-05 10:30:11 | [Vane.Mapper.Generator](https://www.nuget.org/packages/Vane.Mapper.Generator) | 1.0.0 | wqs_486 | Source generator + analyzer for Vane.Mapper (zero-attribute partial Map methods… |
| 2026-12-05 10:30:41 | [DalamudMCP.Cli](https://www.nuget.org/packages/DalamudMCP.Cli) | 1.2.0 | Garume | Windows-local MCP server and CLI bridge for a running FFXIV session through Dal… |
| 2026-12-05 10:31:52 | [Vane.Mapper.DependencyInjection](https://www.nuget.org/packages/Vane.Mapper.DependencyInjection) | 1.0.0 | wqs_486 | Vane.Mapper 的 Microsoft.Extensions.DependencyInjection 薄适配；核心库保持零外部依赖。 |
| 2026-12-05 10:33:07 | [Vane.Mapper.Container](https://www.nuget.org/packages/Vane.Mapper.Container) | 1.0.0 | wqs_486 | Vane.Mapper 的 Vane.Container 原生注册表适配；核心库保持零外部依赖。 |
| 2026-12-05 10:42:01 | [AlbertoPiccioli.Archivio.Xaf](https://www.nuget.org/packages/AlbertoPiccioli.Archivio.Xaf) | 26.1.1 | Alberto Piccioli | Modulo DevExpress XAF (EF Core) per salvare i file caricati fuori dal database:… |
| 2026-12-05 10:42:02 | [AlbertoPiccioli.Archivio](https://www.nuget.org/packages/AlbertoPiccioli.Archivio) | 26.1.1 | Alberto Piccioli | Archivio dei file per applicazioni .NET: l'interfaccia IArchivioFile e l'archiv… |
| 2026-12-05 10:42:02 | [AlbertoPiccioli.Archivio.Blob](https://www.nuget.org/packages/AlbertoPiccioli.Archivio.Blob) | 26.1.1 | Alberto Piccioli | Archivio dei file su Azure Blob Storage per il modulo XAF AlbertoPiccioli.Archi… |
| 2026-12-05 11:04:00 | [CharacterRuntime.Acs](https://www.nuget.org/packages/CharacterRuntime.Acs) | 1.0.0 | Lubomir Klimes | Portable reader and codecs for Microsoft Agent ACS 2.1 and ACS 1.5 character fi… |
| 2026-12-05 11:04:01 | [CharacterRuntime.Core](https://www.nuget.org/packages/CharacterRuntime.Core) | 1.0.0 | Lubomir Klimes | Portable runtime for animated ACS characters: request scheduling, states, branc… |
| 2026-12-05 11:04:03 | [CharacterRuntime.Wpf](https://www.nuget.org/packages/CharacterRuntime.Wpf) | 1.0.0 | Lubomir Klimes | WPF host for CharacterRuntime: rendering, Windows audio output, SAPI 5 speech a… |
| 2026-12-05 11:04:06 | [CharacterRuntime.Blazor](https://www.nuget.org/packages/CharacterRuntime.Blazor) | 1.0.0 | Lubomir Klimes | Blazor WebAssembly host for CharacterRuntime: canvas rendering, Web Audio, brow… |
| 2026-12-05 11:04:08 | [CharacterRuntime.Script](https://www.nuget.org/packages/CharacterRuntime.Script) | 1.0.0 | Lubomir Klimes | CharacterScript for CharacterRuntime: a structured, statically typed BASIC that… |
| 2026-12-05 11:04:08 | [LitmusTest.Evals.Cli](https://www.nuget.org/packages/LitmusTest.Evals.Cli) | 0.1.1-alpha | Mehul Bambarde | Command-line runner for LitmusTest.Evals checks, for CI pipelines that don't wa… |
| 2026-12-05 11:04:08 | [LitmusTest.Evals](https://www.nuget.org/packages/LitmusTest.Evals) | 0.1.1-alpha | Mehul Bambarde | Deterministic-first evals for LLM output: cheap code-based checks run first, wi… |
| 2026-12-05 11:04:09 | [CharacterRuntime.Pack](https://www.nuget.org/packages/CharacterRuntime.Pack) | 1.0.0 | Lubomir Klimes | CharacterPack for CharacterRuntime: open, verify and load .charpack packages of… |
| 2026-12-05 11:04:10 | [CharacterRuntime.ScriptPack](https://www.nuget.org/packages/CharacterRuntime.ScriptPack) | 1.0.0 | Lubomir Klimes | Bridge between CharacterRuntime.Script and CharacterRuntime.Pack: runs and vali… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
