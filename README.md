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

## Latest list — 2026-12-03 16:23 UTC

New packages created between 2026-12-03 15:23 UTC and 2026-12-03 16:23 UTC.

[Full CSV](data/new-nuget-packages-2026-12-03T16-23-03-471162Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-03 15:23:51 | [Jitar.Lab5.ShopDiscounts](https://www.nuget.org/packages/Jitar.Lab5.ShopDiscounts) | 1.0.0 | Dasha Jitar | A simple library for calculating shopping discounts. |
| 2026-12-03 15:39:17 | [PureDb](https://www.nuget.org/packages/PureDb) | 1.0.0 | PureDb contributors | A fully managed .NET 10 embedded database with SQL, key-value storage, JSON, tr… |
| 2026-12-03 15:40:32 | [PureDb.SqliteCompatibility](https://www.nuget.org/packages/PureDb.SqliteCompatibility) | 1.0.0 | PureDb contributors | Read and write supported SQLite format 3 files with PureDb using managed code,… |
| 2026-12-03 15:41:16 | [Omu.AwesomeMvc.Utils](https://www.nuget.org/packages/Omu.AwesomeMvc.Utils) | 1.0.5 | Valentin Plămădeală | Utils for Omu.AwesomeMvc, grid buttons and preset columns, icons, preset combin… |
| 2026-12-03 15:52:46 | [LegateAI](https://www.nuget.org/packages/LegateAI) | 0.1.0 | iyulab | Reference implementation of the LegateAI records: validates a record against th… |
| 2026-12-03 15:56:34 | [IdealPostcodes](https://www.nuget.org/packages/IdealPostcodes) | 0.1.1 | Ideal Postcodes | .NET client for the Ideal Postcodes API: UK and international address search, p… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
