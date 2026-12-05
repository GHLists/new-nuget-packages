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

## Latest list — 2026-12-05 23:19 UTC

New packages created between 2026-12-05 22:19 UTC and 2026-12-05 23:19 UTC.

[Full CSV](data/new-nuget-packages-2026-12-05T23-19-42-591619Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-05 22:23:11 | [SqlArtisan](https://www.nuget.org/packages/SqlArtisan) | 1.0.0 | h.tacayama | Write SQL, in C#. A type-safe SQL query builder for MySQL, Oracle, PostgreSQL,… |
| 2026-12-05 22:23:13 | [SqlArtisan.TableClassGen](https://www.nuget.org/packages/SqlArtisan.TableClassGen) | 1.0.0 | h.tacayama | Generates C# table classes for SqlArtisan from a live MySQL, Oracle, PostgreSQL… |
| 2026-12-05 22:23:13 | [SqlArtisan.Dapper](https://www.nuget.org/packages/SqlArtisan.Dapper) | 1.0.0 | h.tacayama | Dapper integration for SqlArtisan: IDbConnection extensions that build a SqlArt… |
| 2026-12-05 22:23:17 | [SqlArtisan.ArrayBind](https://www.nuget.org/packages/SqlArtisan.ArrayBind) | 1.0.0 | h.tacayama | Oracle array-bind execution for SqlArtisan: run SqlArtisan-built INSERT/UPDATE/… |
| 2026-12-05 22:27:11 | [AvroSourceGenerator.Cli](https://www.nuget.org/packages/AvroSourceGenerator.Cli) | 0.8.0 | sadicangel | Generate C# models from Avro schemas, protocols, and IDL on demand. |
| 2026-12-05 22:27:14 | [AvroSourceGenerator.Core](https://www.nuget.org/packages/AvroSourceGenerator.Core) | 0.8.0 | sadicangel | Avro parsing and compilation APIs for advanced integrations. These implementati… |
| 2026-12-05 22:30:05 | [PqcPoly](https://www.nuget.org/packages/PqcPoly) | 0.1.0 | Andy Gocke | ML-DSA, ML-KEM, and Composite ML-DSA for .NET on every platform: System.Securit… |
| 2026-12-05 22:58:51 | [LabOrchestra.Sdk](https://www.nuget.org/packages/LabOrchestra.Sdk) | 0.1.0 | LabOrchestra contributors | The SDK of LabOrchestra: write devices (drivers) in C# that run inside the LabO… |
| 2026-12-05 23:00:31 | [Nementis.Maui.NFC.Contracts](https://www.nuget.org/packages/Nementis.Maui.NFC.Contracts) | 2.0.0 | Nementis | Headless portable contracts of the Nementis MAUI NFC library. |
| 2026-12-05 23:00:36 | [Nementis.Maui.NFC](https://www.nuget.org/packages/Nementis.Maui.NFC) | 2.0.0 | Nementis | Headless MAUI NFC sessions, NDEF reader/writer operations and platform-specific… |
| 2026-12-05 23:03:00 | [ActualLab.Crossgen2.Patched](https://www.nuget.org/packages/ActualLab.Crossgen2.Patched) | 11.0.0.1 | ActualLab | The .NET crossgen2 (ReadyToRun compiler), patched so ReadyToRun code for Linux… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
