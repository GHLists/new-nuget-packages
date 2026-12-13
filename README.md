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

## Latest list — 2026-12-13 00:20 UTC

New packages created between 2026-12-12 23:20 UTC and 2026-12-13 00:20 UTC.

[Full CSV](data/new-nuget-packages-2026-12-13T00-20-41-039177Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-12 23:22:50 | [Dotbound.Attributes](https://www.nuget.org/packages/Dotbound.Attributes) | 0.2.0 | David Retzlaff | Attributes that declare the Dotbound architecture model (layers, bounded contex… |
| 2026-12-12 23:40:40 | [BioLang](https://www.nuget.org/packages/BioLang) | 1.9.0 | Raj Bandi | The BioLang bioinformatics engine for .NET: call BioLang's builtins with .NET v… |
| 2026-12-12 23:49:43 | [PnP.Core.Modernization](https://www.nuget.org/packages/PnP.Core.Modernization) | 1.19.37-nightly | PnP | Convert classic SharePoint Online wiki, web part, blog, publishing, and Enterpr… |
| 2026-12-12 23:52:38 | [Typeport.Duplex.Driver.Stream.Sources](https://www.nuget.org/packages/Typeport.Duplex.Driver.Stream.Sources) | 0.1.2 | ayecue | The C# sources of Typeport.Duplex.Driver.Stream, compiled into the project that… |
| 2026-12-12 23:58:41 | [Arcanic.Repository.Dapper](https://www.nuget.org/packages/Arcanic.Repository.Dapper) | 0.1.0 | Intello Solutions | The repository and unit of work patterns on Dapper: base repositories for the w… |
| 2026-12-12 23:58:42 | [Arcanic.Repository.Dapper.Sqlite](https://www.nuget.org/packages/Arcanic.Repository.Dapper.Sqlite) | 0.1.0 | Intello Solutions | SQLite for the Dapper repositories of Arcanic.Repository: UseDapperSqlite(conne… |
| 2026-12-12 23:58:43 | [Arcanic.Repository.Abstractions](https://www.nuget.org/packages/Arcanic.Repository.Abstractions) | 0.1.0 | Intello Solutions | Abstractions for Arcanic.Repository: Entity, AggregateRoot, IRepository and IUn… |
| 2026-12-12 23:58:44 | [Arcanic.Repository.EntityFrameworkCore](https://www.nuget.org/packages/Arcanic.Repository.EntityFrameworkCore) | 0.1.0 | Intello Solutions | The repository and unit of work patterns on Entity Framework Core: base reposit… |
| 2026-12-12 23:58:44 | [Arcanic.Repository](https://www.nuget.org/packages/Arcanic.Repository) | 0.1.0 | Intello Solutions | The core of Arcanic.Repository, whatever the data access technology: the IUnitO… |
| 2026-12-12 23:58:45 | [Arcanic.Repository.OpenTelemetry](https://www.nuget.org/packages/Arcanic.Repository.OpenTelemetry) | 0.1.0 | Intello Solutions | OpenTelemetry integration for Arcanic.Repository (Entity Framework Core and Dap… |
| 2026-12-13 00:08:00 | [DatadogNet.RUMPrelaunch.Android](https://www.nuget.org/packages/DatadogNet.RUMPrelaunch.Android) | 3.17.0.1 | s.bokatuk | Packages dd-sdk-android-rum-prelaunch. Opt-in Android content provider for meas… |
| 2026-12-13 00:08:07 | [DatadogNet.RUMInternal.Android](https://www.nuget.org/packages/DatadogNet.RUMInternal.Android) | 3.17.0.1 | s.bokatuk | Packages dd-sdk-android-rum-internal. Startup timing infrastructure shared by D… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
