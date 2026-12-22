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

## Latest list — 2026-12-22 04:19 UTC

New packages created between 2026-12-22 03:22 UTC and 2026-12-22 04:19 UTC.

[Full CSV](data/new-nuget-packages-2026-12-22T04-19-59-77105Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-22 03:32:04 | [NCode.Coordination.Consul](https://www.nuget.org/packages/NCode.Coordination.Consul) | 0.25.0 | NCode Group | The Consul provider of NCode.Coordination: coordination over Consul 2.0 or late… |
| 2026-12-22 03:57:11 | [IoNepal.NepaliDate](https://www.nuget.org/packages/IoNepal.NepaliDate) | 1.0.0 | Jyotis Patro | Official Bikram Sambat (Nepali) date library by Jyotis Patro (ionepal.com): BS/… |
| 2026-12-22 03:58:24 | [Modelwright.Markdown](https://www.nuget.org/packages/Modelwright.Markdown) | 1.2.0 | Ahsan Ullah | Markdown contract reference emitter for Modelwright. |
| 2026-12-22 03:58:25 | [Modelwright.JsonSchema](https://www.nuget.org/packages/Modelwright.JsonSchema) | 1.2.0 | Ahsan Ullah | JSON Schema (2020-12) emitter for Modelwright. |
| 2026-12-22 03:58:26 | [Modelwright.TypeScript](https://www.nuget.org/packages/Modelwright.TypeScript) | 1.2.0 | Ahsan Ullah | TypeScript emitter for Modelwright: interfaces and enums for contract models. |
| 2026-12-22 03:58:27 | [Modelwright.Mapster](https://www.nuget.org/packages/Modelwright.Mapster) | 1.2.0 | Ahsan Ullah | Mapster configuration emitter for Modelwright (generated IRegister with partial… |
| 2026-12-22 04:01:21 | [EngineeredWood.DeltaLake.UniForm.Iceberg](https://www.nuget.org/packages/EngineeredWood.DeltaLake.UniForm.Iceberg) | 0.5.0 | clast-project | Delta Lake UniForm for Iceberg: generates Apache Iceberg metadata for a Delta t… |
| 2026-12-22 04:01:27 | [EngineeredWood.Iceberg.Rest](https://www.nuget.org/packages/EngineeredWood.Iceberg.Rest) | 0.5.0 | clast-project | An Apache Iceberg REST catalog client for EngineeredWood: namespaces, tables an… |
| 2026-12-22 04:01:29 | [EngineeredWood.Iceberg.Table](https://www.nuget.org/packages/EngineeredWood.Iceberg.Table) | 0.5.0 | clast-project | Apache Iceberg table data for .NET: reads Parquet, ORC and Avro data files as A… |
| 2026-12-22 04:01:35 | [EngineeredWood.TableFormat](https://www.nuget.org/packages/EngineeredWood.TableFormat) | 0.5.0 | clast-project | Table-format code that EngineeredWood's Delta Lake and Iceberg packages share a… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
