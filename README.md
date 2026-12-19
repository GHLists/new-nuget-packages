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

## Latest list — 2026-12-19 04:18 UTC

New packages created between 2026-12-19 03:21 UTC and 2026-12-19 04:18 UTC.

[Full CSV](data/new-nuget-packages-2026-12-19T04-18-59-339206Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-19 03:23:30 | [LgSerialClient](https://www.nuget.org/packages/LgSerialClient) | 1.0.0 | Neil Colvin | Independent LG TV RS-232 command and response protocol library. |
| 2026-12-19 03:27:04 | [FastIOCS.Bundler](https://www.nuget.org/packages/FastIOCS.Bundler) | 0.2.0 | anthony-sv | Builds the single file that a judge needs: your C# solution with the FastIOCS l… |
| 2026-12-19 03:55:41 | [Tdl.Gen.CSharp](https://www.nuget.org/packages/Tdl.Gen.CSharp) | 0.6.5 | Erik Rasmussen | The csharp backend for TDL, the Type Description Language: tdl gen runs it from… |
| 2026-12-19 04:03:05 | [Almsora.LlmKit](https://www.nuget.org/packages/Almsora.LlmKit) | 0.1.0 | Almsora | Reliable LLM toolkit for .NET on top of Microsoft.Extensions.AI: typed structur… |
| 2026-12-19 04:03:33 | [Alex.Framework.Deploy](https://www.nuget.org/packages/Alex.Framework.Deploy) | 2.3.13 | Alex Lee | ctmdms@163.com |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
