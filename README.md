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

## Latest list — 2027-01-02 06:20 UTC

New packages created between 2027-01-02 05:19 UTC and 2027-01-02 06:20 UTC.

[Full CSV](data/new-nuget-packages-2027-01-02T06-20-47-439422Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2027-01-02 05:28:44 | [ISL.NetFramework.Auditing](https://www.nuget.org/packages/ISL.NetFramework.Auditing) | 1.0.0 | ISL.com | Central, fully-managed audit log for ISL backend services: the star-schema audi… |
| 2027-01-02 05:37:51 | [JonjubNet.Formulas](https://www.nuget.org/packages/JonjubNet.Formulas) | 6.0.0 | Onuar Jiménez | Fórmulas de mercado de un solo paso para .NET: operaciones aritméticas, descrip… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
