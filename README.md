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

## Latest list — 2026-12-10 02:19 UTC

New packages created between 2026-12-10 01:20 UTC and 2026-12-10 02:19 UTC.

[Full CSV](data/new-nuget-packages-2026-12-10T02-19-54-57924Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-10 01:28:25 | [ArachnoRete.Core](https://www.nuget.org/packages/ArachnoRete.Core) | 1.0.0 | Steven Orton | Core Rete discrimination network nodes, Truth Maintenance System (TMS), graph w… |
| 2026-12-10 01:28:27 | [ArachnoRete.Engine](https://www.nuget.org/packages/ArachnoRete.Engine) | 1.0.0 | Steven Orton | Fluent C# rule builder, forward-chaining execution engine, Beta-node sharing re… |
| 2026-12-10 01:36:20 | [MQDModding.MQDTemplate](https://www.nuget.org/packages/MQDModding.MQDTemplate) | 0.1.0 | OneAutumnMango | A hot-reloadable BepInEx 5 mod template for the MQDFramework modding framework. |
| 2026-12-10 01:40:06 | [Structly.AI.Gemini](https://www.nuget.org/packages/Structly.AI.Gemini) | 0.13.0 | menk-dev | Typed, structured LLM output for automated .NET workflows. |
| 2026-12-10 01:58:42 | [MetaFrm.Config.DefaultFactoryConfig.net11.0](https://www.nuget.org/packages/MetaFrm.Config.DefaultFactoryConfig.net11.0) | 11.0.1 | dsun | Meta Framework (Multi platform & Meta management) |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
