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

## Latest list — 2026-12-30 20:20 UTC

New packages created between 2026-12-30 19:22 UTC and 2026-12-30 20:20 UTC.

[Full CSV](data/new-nuget-packages-2026-12-30T20-20-39-233188Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-30 19:42:22 | [Acme.WinUI.MVVM.Plus.Templates](https://www.nuget.org/packages/Acme.WinUI.MVVM.Plus.Templates) | 0.9.6 | Štěpán Gorčík | Šablona aplikace WinUI 3 MVVM Plus pro dotnet new. |
| 2026-12-30 19:55:11 | [TFM.Barcodes](https://www.nuget.org/packages/TFM.Barcodes) | 1.26.365.1 | Two Fat Monkeys | Barcode encoding for .NET with no dependencies: Code 128, Code 39, Code 93, EAN… |
| 2026-12-30 20:03:03 | [Agni.Money](https://www.nuget.org/packages/Agni.Money) | 2.3.0 | Agni contributors | Exact amounts of money for .NET, counted in whole cents or other smallest units… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
