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

## Latest list — 2026-12-23 17:19 UTC

New packages created between 2026-12-23 16:19 UTC and 2026-12-23 17:19 UTC.

[Full CSV](data/new-nuget-packages-2026-12-23T17-19-41-634516Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-23 16:22:52 | [Skanr.Conventions](https://www.nuget.org/packages/Skanr.Conventions) | 1.4.1 | Mark Warpool | Assembly-level attributes and conventions for compile-time dependency injection… |
| 2026-12-23 16:37:04 | [Majorsilence.CrystalCmd.Testcontainers](https://www.nuget.org/packages/Majorsilence.CrystalCmd.Testcontainers) | 2.0.18 | Majorsilence | Runs CrystalCmd in containers for integration tests: the API, the Majorsilence.… |
| 2026-12-23 16:38:45 | [BigQueryWrapper](https://www.nuget.org/packages/BigQueryWrapper) | 1.0.1 | László Nemes | ADO.NET provider for Google BigQuery: DbConnection, DbCommand, DbDataReader, pa… |
| 2026-12-23 16:41:30 | [Typeport.Duplex.Security.Sources](https://www.nuget.org/packages/Typeport.Duplex.Security.Sources) | 0.6.0 | ayecue | The C# sources of Typeport.Duplex.Security, compiled into the project that refe… |
| 2026-12-23 16:41:44 | [Typeport.Duplex.Security](https://www.nuget.org/packages/Typeport.Duplex.Security) | 0.6.0 | ayecue | Package Description |
| 2026-12-23 16:42:00 | [Chrononuensis.Generators](https://www.nuget.org/packages/Chrononuensis.Generators) | 0.41.0 | Cédric L. Charlier | Consumer-facing Roslyn source generator for named Chrononuensis calendar period… |
| 2026-12-23 16:48:51 | [DexterController.Connectivity](https://www.nuget.org/packages/DexterController.Connectivity) | 1.7.0 | Champalimaud Foundation | Unified connectivity layer for the Dexter hand controller (UART and BLE transpo… |
| 2026-12-23 16:50:10 | [Ekin.Templates](https://www.nuget.org/packages/Ekin.Templates) | 1.0.0 | erkmangelis | A hardened ASP.NET Core HTTP API template for .NET 10 with optional sign-in (AS… |
| 2026-12-23 16:50:11 | [Ekin](https://www.nuget.org/packages/Ekin) | 1.0.0 | erkmangelis | Generate and update projects from the Ekin .NET templates: presets, interactive… |
| 2026-12-23 16:51:34 | [Noxun.Auth.Service11](https://www.nuget.org/packages/Noxun.Auth.Service11) | 1.0.0 | Noxun | Módulo de Autenticación compartido con JWT y HMACSHA512 para proyectos .NET. |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
