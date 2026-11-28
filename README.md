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

## Latest list — 2026-11-28 16:19 UTC

New packages created between 2026-11-28 15:19 UTC and 2026-11-28 16:19 UTC.

[Full CSV](data/new-nuget-packages-2026-11-28T16-19-57-507137Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-11-28 15:21:11 | [PatTech.Localization.Avalonia12](https://www.nuget.org/packages/PatTech.Localization.Avalonia12) | 1.7.0 | Patrick Zahra | Puts Words in the AXAML of an Avalonia 12 app: the {l:Words key} markup extensi… |
| 2026-11-28 15:23:39 | [RunesHela](https://www.nuget.org/packages/RunesHela) | 1.0.0 | karlmoriaty | Compile-time CLI framework for .NET: declare commands once and generate parsing… |
| 2026-11-28 15:27:07 | [SvetlanaPivovarovaMathLib2026](https://www.nuget.org/packages/SvetlanaPivovarovaMathLib2026) | 1.0.0 | Svetlana Pivovarova | Test library for Lab 5 — demonstrates public and internal classes |
| 2026-11-28 15:27:42 | [Incursa.Types.Primitives](https://www.nuget.org/packages/Incursa.Types.Primitives) | 2026.11.28.926 | Incursa | Dependency-free shared value types and foundational contracts for Incursa .NET… |
| 2026-11-28 15:40:04 | [JMI.Net11.Aspire.IoTSimulator.DPS.MultiDevice.Template](https://www.nuget.org/packages/JMI.Net11.Aspire.IoTSimulator.DPS.MultiDevice.Template) | 11.0.2827 | Jon Mikel Inza | Accelerate and simplify the creation of IoT device simulators with Azure DPS, A… |
| 2026-11-28 15:44:02 | [Doka.Tabular](https://www.nuget.org/packages/Doka.Tabular) | 1.0.0 | Dominic Kalkbrenner | Typed CSV and Excel import and export with immutable column maps, without third… |
| 2026-11-28 15:44:25 | [Doka.Tabular.EntityFrameworkCore](https://www.nuget.org/packages/Doka.Tabular.EntityFrameworkCore) | 1.0.0 | Dominic Kalkbrenner | EF Core insert, upsert, lookup and journals for Doka.Tabular imports and export… |
| 2026-11-28 15:46:01 | [Wry.NET](https://www.nuget.org/packages/Wry.NET) | 1.0.0 | George Samartzidis | Cross-platform native webview library built on wry + tao, with a managed .NET P… |
| 2026-11-28 15:46:32 | [Wry.NET.Bridge](https://www.nuget.org/packages/Wry.NET.Bridge) | 1.0.0 | George Samartzidis | Typed RPC bridge with auto-generated TypeScript bindings for Wry.NET-based webv… |
| 2026-11-28 16:00:52 | [Packata.Ossie](https://www.nuget.org/packages/Packata.Ossie) | 1.40.0 | Cédric L. Charlier | Read and write native Apache Ossie Layer 1 semantic models in YAML and JSON. |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
