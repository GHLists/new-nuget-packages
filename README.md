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

## Latest list — 2026-12-22 22:21 UTC

New packages created between 2026-12-22 21:19 UTC and 2026-12-22 22:21 UTC.

[Full CSV](data/new-nuget-packages-2026-12-22T22-21-50-048548Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-22 21:24:00 | [MasonLab.DataPort.Csv](https://www.nuget.org/packages/MasonLab.DataPort.Csv) | 0.1.0 | MasonLab | CSV for MasonLab DataPort: read uploads into text rows with their line numbers… |
| 2026-12-22 21:24:00 | [MasonLab.DataPort](https://www.nuget.org/packages/MasonLab.DataPort) | 0.1.0 | MasonLab | The format-free core of MasonLab DataPort: one model for importing and exportin… |
| 2026-12-22 21:24:01 | [MasonLab.DataPort.Excel.Templates](https://www.nuget.org/packages/MasonLab.DataPort.Excel.Templates) | 0.1.0 | MasonLab | Excel import templates for MasonLab DataPort: the workbook users download, fill… |
| 2026-12-22 21:32:41 | [Selvage.Build](https://www.nuget.org/packages/Selvage.Build) | 1.0.0 | Simon AI Labs | Proves the rules of C# methods in dotnet build with Lean 4, against the compile… |
| 2026-12-22 21:32:44 | [Selvage.Sdk](https://www.nuget.org/packages/Selvage.Sdk) | 1.0.0 | Simon AI Labs | MSBuild SDK for C# projects whose rules are proven in the build with Lean 4 aga… |
| 2026-12-22 21:36:51 | [QualDeptLogger2026](https://www.nuget.org/packages/QualDeptLogger2026) | 1.0.0 | your_name | Package Description |
| 2026-12-22 21:38:19 | [IcedTasks.Analyzers](https://www.nuget.org/packages/IcedTasks.Analyzers) | 0.12.0-beta004 | TheAngryByrd | F# analyzers for IcedTasks. ICED001 finds recursive calls that tailCallCancella… |
| 2026-12-22 21:42:50 | [ClientCommand.CustomEnvironmentConfig.Validation](https://www.nuget.org/packages/ClientCommand.CustomEnvironmentConfig.Validation) | 1.0.0 | Client Command | Adds a --validate-env argument to applications that load settings with CustomEn… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
