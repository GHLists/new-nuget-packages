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

## Latest list — 2026-12-15 09:20 UTC

New packages created between 2026-12-15 08:21 UTC and 2026-12-15 09:20 UTC.

[Full CSV](data/new-nuget-packages-2026-12-15T09-20-15-539278Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-15 08:24:21 | [Mehedi.Mediator](https://www.nuget.org/packages/Mehedi.Mediator) | 1.0.0 | Md Mehedi Hasan | A small, fast in-process mediator for .NET: requests (commands/queries), notifi… |
| 2026-12-15 08:24:31 | [Kleidouchos](https://www.nuget.org/packages/Kleidouchos) | 0.5.0 | kleidouchos contributors | Read, write, delete and list secrets through one small interface, in the store… |
| 2026-12-15 08:24:36 | [Kleidouchos.AwsSecretsManager](https://www.nuget.org/packages/Kleidouchos.AwsSecretsManager) | 0.5.0 | kleidouchos contributors | The aws-secrets-manager provider for Kleidouchos, on the AWS SDK for .NET. Call… |
| 2026-12-15 08:32:48 | [ModsuModTemplate](https://www.nuget.org/packages/ModsuModTemplate) | 0.1.0 | ModsuDev | dotnet new template for creating Modsu mods for osu!lazer. |
| 2026-12-15 08:33:05 | [ModsuPluginTemplate](https://www.nuget.org/packages/ModsuPluginTemplate) | 0.1.0 | ModsuDev | dotnet new template for creating Modsu plugins for osu!lazer. |
| 2026-12-15 08:44:19 | [LTRData.DiscUtils.StorageSpaces](https://www.nuget.org/packages/LTRData.DiscUtils.StorageSpaces) | 1.0.93 | Kenneth Bell,LordMike,Olof La… | Managed .NET support for reading Windows Storage Spaces pools (experimental, re… |
| 2026-12-15 08:46:11 | [MasonLab.Globalization](https://www.nuget.org/packages/MasonLab.Globalization) | 0.1.0 | MasonLab | Culture and money helpers for .NET with no dependencies: compose a culture, a c… |
| 2026-12-15 09:00:32 | [MeshTopologyToolkit.UltimateTrim](https://www.nuget.org/packages/MeshTopologyToolkit.UltimateTrim) | 0.0.104 | MeshTopologyToolkit contribut… | Ultimate Trim toolkit: trim sheet description, trim texture generation and auto… |
| 2026-12-15 09:00:44 | [MeshTopologyToolkit.UltimateTrim.Editor](https://www.nuget.org/packages/MeshTopologyToolkit.UltimateTrim.Editor) | 0.0.104 | MeshTopologyToolkit contribut… | Visual editor for the mapping of model surfaces to the trims of an Ultimate Tri… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
