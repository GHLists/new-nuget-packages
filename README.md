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

## Latest list — 2026-12-03 00:21 UTC

New packages created between 2026-12-02 23:21 UTC and 2026-12-03 00:21 UTC.

[Full CSV](data/new-nuget-packages-2026-12-03T00-21-26-588897Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-02 23:30:50 | [NuGetFunctionalTest_82042e76620f480b83260aaa4ccca850](https://www.nuget.org/packages/NuGetFunctionalTest_82042e76620f480b83260aaa4ccca850) | 1.0.0-v639318510467… | cloudtest | This is a test package created by the NuGet team. |
| 2026-12-02 23:33:32 | [Xcalibur.Avalonia.ModernUI](https://www.nuget.org/packages/Xcalibur.Avalonia.ModernUI) | 1.0.0 | Joshua Arzt | A theme library that brings the look of Modern UI for WPF (MUI) to Avalonia: Li… |
| 2026-12-02 23:39:57 | [77ddf9a0bafa4fc28fb8f8ae58e7f81dPackageWithDotCsNames.Cs](https://www.nuget.org/packages/77ddf9a0bafa4fc28fb8f8ae58e7f81dPackageWithDotCsNames.Cs) | 1.0.0 | cloudtest | This is a test package created by the NuGet team. |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
