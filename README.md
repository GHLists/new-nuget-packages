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

## Latest list — 2026-12-22 20:22 UTC

New packages created between 2026-12-22 19:22 UTC and 2026-12-22 20:22 UTC.

[Full CSV](data/new-nuget-packages-2026-12-22T20-22-50-525998Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-22 19:28:05 | [ldy985.EseNT.Core](https://www.nuget.org/packages/ldy985.EseNT.Core) | 0.1.0-preview | Lasse Dyrsted | Read-only reader for ESE (esent.dll) database files: tables, rows, indexes, lon… |
| 2026-12-22 19:28:49 | [Defement.Controls.Wpf](https://www.nuget.org/packages/Defement.Controls.Wpf) | 0.1.0 | Sleddie | Provides sets of controls and windows for WPF projects. |
| 2026-12-22 19:37:02 | [SungakoPay](https://www.nuget.org/packages/SungakoPay) | 0.2.0 | Sungako Technologies | Official SungakoPay .NET SDK, generated from the Partner API OpenAPI contract. |
| 2026-12-22 19:46:02 | [OBaseSms](https://www.nuget.org/packages/OBaseSms) | 27.0.25 | Oesam Technology | OBase Framework |
| 2026-12-22 19:47:31 | [API.Defontana.InterfazAPI.DAL](https://www.nuget.org/packages/API.Defontana.InterfazAPI.DAL) | 10.0.7.1 | Ingeniería Defontana | Package Description |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
