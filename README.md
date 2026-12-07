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

## Latest list — 2026-12-07 15:20 UTC

New packages created between 2026-12-07 14:19 UTC and 2026-12-07 15:20 UTC.

[Full CSV](data/new-nuget-packages-2026-12-07T15-20-38-908892Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-07 14:28:32 | [C-Sharp-V.CawdTranslation-Debug](https://www.nuget.org/packages/C-Sharp-V.CawdTranslation-Debug) | 1.5.0 | David Le Bansais | The translation library used in C#V to create Dafny code from C#. |
| 2026-12-07 14:28:33 | [C-Sharp-V.CawdTranslation](https://www.nuget.org/packages/C-Sharp-V.CawdTranslation) | 1.5.0 | David Le Bansais | The translation library used in C#V to create Dafny code from C#. |
| 2026-12-07 14:35:05 | [SharpDeps.Cli.win-x64](https://www.nuget.org/packages/SharpDeps.Cli.win-x64) | 0.7.0 | SharpDeps.Cli | Index a .NET solution locally. Search C# symbols, find callers and callees, and… |
| 2026-12-07 14:35:09 | [SharpDeps.Cli.any](https://www.nuget.org/packages/SharpDeps.Cli.any) | 0.7.0 | SharpDeps.Cli | Index a .NET solution locally. Search C# symbols, find callers and callees, and… |
| 2026-12-07 14:35:12 | [SharpDeps.Mcp.win-x64](https://www.nuget.org/packages/SharpDeps.Mcp.win-x64) | 0.7.0 | SharpDeps.Mcp | A Model Context Protocol (MCP) server for AI coding assistants. Search C# symbo… |
| 2026-12-07 14:35:16 | [SharpDeps.Mcp.any](https://www.nuget.org/packages/SharpDeps.Mcp.any) | 0.7.0 | SharpDeps.Mcp | A Model Context Protocol (MCP) server for AI coding assistants. Search C# symbo… |
| 2026-12-07 14:48:03 | [Knowit.Umbraco.BlockPreview](https://www.nuget.org/packages/Knowit.Umbraco.BlockPreview) | 4.0.0 | KasparBoelKjeldsen | Live block grid and block list previews in the Umbraco backoffice without savin… |
| 2026-12-07 14:51:05 | [BagIt.NET.Core](https://www.nuget.org/packages/BagIt.NET.Core) | 1.0.0 | Wim Dedulle | Create, open, validate and save BagIt packages. A .NET port of bagit-python (Ba… |
| 2026-12-07 14:52:46 | [PowerTraces.ClickHouse](https://www.nuget.org/packages/PowerTraces.ClickHouse) | 3.8.0 | PowerTraces contributors | ClickHouse provider for PowerTraces — exports traces/logs straight to ClickHous… |
| 2026-12-07 15:04:07 | [RudderStack.AI.Check](https://www.nuget.org/packages/RudderStack.AI.Check) | 0.19.0 | RudderStack | Validate AI event captures and print redacted migration diffs. |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
