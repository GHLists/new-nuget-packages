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

## Latest list — 2026-12-01 07:19 UTC

New packages created between 2026-12-01 06:21 UTC and 2026-12-01 07:19 UTC.

[Full CSV](data/new-nuget-packages-2026-12-01T07-19-53-276015Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-01 06:51:50 | [Karu.Extensions.Testing](https://www.nuget.org/packages/Karu.Extensions.Testing) | 0.1.2 | Karu contributors | Test helpers for Karu extension unit tests; works with any test framework. |
| 2026-12-01 06:51:50 | [Karu.Metamodel](https://www.nuget.org/packages/Karu.Metamodel) | 0.1.2 | Karu contributors | The Karu metamodel built from a loaded model. Brought in by Karu.Extensions.Tes… |
| 2026-12-01 06:51:51 | [Karu.Extensions](https://www.nuget.org/packages/Karu.Extensions) | 0.1.2 | Karu contributors | The Karu in-process extension host: loading and contract matching. Brought in b… |
| 2026-12-01 06:51:52 | [Karu.Extensions.Sdk](https://www.nuget.org/packages/Karu.Extensions.Sdk) | 0.1.2 | Karu contributors | Contracts and record types for Karu C# extensions: calculations, rules, handler… |
| 2026-12-01 06:51:52 | [Karu.Model](https://www.nuget.org/packages/Karu.Model) | 0.1.2 | Karu contributors | Loads and validates a Karu model folder (application, UI and infrastructure YAM… |
| 2026-12-01 06:51:53 | [Karu.Extensions.Generator](https://www.nuget.org/packages/Karu.Extensions.Generator) | 0.1.2 | Karu contributors | Roslyn generator for typed Karu extension authoring from the application YAML (… |
| 2026-12-01 06:55:14 | [Buyanov.Lab5.LessonTime](https://www.nuget.org/packages/Buyanov.Lab5.LessonTime) | 1.0.0 | Буянов Никита Романович | Calculates the finish time of a set of 45-minute lessons. |
| 2026-12-01 06:56:12 | [YouTrack.DotNet.Contracts](https://www.nuget.org/packages/YouTrack.DotNet.Contracts) | 0.1.3 | IvanMarkitan | Request and response models for the YouTrack.DotNet client, generated from the… |
| 2026-12-01 06:56:13 | [YouTrack.DotNet](https://www.nuget.org/packages/YouTrack.DotNet) | 0.1.3 | IvanMarkitan | Typed .NET client for the YouTrack REST API, generated from the YouTrack 2026.3… |
| 2026-12-01 07:00:58 | [StudentLab.NugetDemo](https://www.nuget.org/packages/StudentLab.NugetDemo) | 1.0.0 | a_aghh | Демонстрационный пакет для лабораторной работы |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
