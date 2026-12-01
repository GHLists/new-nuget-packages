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

## Latest list — 2026-12-01 23:21 UTC

New packages created between 2026-12-01 22:20 UTC and 2026-12-01 23:21 UTC.

[Full CSV](data/new-nuget-packages-2026-12-01T23-21-00-826912Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-01 22:36:50 | [Hexalith.Folders.Cli](https://www.nuget.org/packages/Hexalith.Folders.Cli) | 2.4.0 | Hexalith Contributors | Compatibility binary, not retired; see "Legacy compatibility surfaces" in the r… |
| 2026-12-01 22:36:55 | [Hexalith.Folders.ServiceDefaults](https://www.nuget.org/packages/Hexalith.Folders.ServiceDefaults) | 2.4.0 | Hexalith Contributors | Tenant-scoped repository-backed folder management module for .NET built on Hexa… |
| 2026-12-01 22:37:31 | [A2UI.Agent](https://www.nuget.org/packages/A2UI.Agent) | 1.0.0 | A2UI.Agent | Provider-neutral A2UI Agent SDK for .NET. |
| 2026-12-01 22:38:00 | [A2UI.Core](https://www.nuget.org/packages/A2UI.Core) | 1.0.0 | A2UI.Core | Headless A2UI protocol and state engine for .NET. |
| 2026-12-01 22:46:42 | [AnyCli](https://www.nuget.org/packages/AnyCli) | 1.0.0 | Adam Shirt | A source-generated, AOT-friendly command-line framework for .NET |
| 2026-12-01 22:46:44 | [AnyCli.SpectreConsole](https://www.nuget.org/packages/AnyCli.SpectreConsole) | 1.0.0 | Adam Shirt | Spectre.Console adaptor for AnyCli command-line applications, including ANSI co… |
| 2026-12-01 22:53:09 | [SharpCoder.Cli](https://www.nuget.org/packages/SharpCoder.Cli) | 0.25.0 | Rob | Interactive terminal coding agent built on SharpCoder, with streaming output, i… |
| 2026-12-01 22:53:19 | [JRK.JevRunner.Imaging](https://www.nuget.org/packages/JRK.JevRunner.Imaging) | 0.9.1 | Jeppe Roi Kristensen | Optional image helpers for JRK.JevRunner. Validate image files, proportionally… |
| 2026-12-01 22:58:07 | [Ambystech.Relate.AgentFramework](https://www.nuget.org/packages/Ambystech.Relate.AgentFramework) | 1.1.0 | Ambystech | Graph recall for Microsoft Agent Framework using embedded Relate. |
| 2026-12-01 23:02:00 | [CODE.Framework.Services.Dsl](https://www.nuget.org/packages/CODE.Framework.Services.Dsl) | 2.4.0 | Markus Egger Inc. | Build-time tooling for the CODE Framework Services contract DSL |
| 2026-12-01 23:08:27 | [Xyo.Client](https://www.nuget.org/packages/Xyo.Client) | 0.1.0 | Arie Trouw | Primary C#/.NET SDK for XYO Protocol 2.0 and the XL1 Chain Protocol |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
