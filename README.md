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

## Latest list — 2026-12-11 04:20 UTC

New packages created between 2026-12-11 03:21 UTC and 2026-12-11 04:20 UTC.

[Full CSV](data/new-nuget-packages-2026-12-11T04-20-55-282669Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-11 03:42:47 | [Themia.Logging.Abstractions](https://www.nuget.org/packages/Themia.Logging.Abstractions) | 0.74.4 | Sarawut Phaekuntod | Logging seams shared by Themia packages that must not depend on each other. Fra… |
| 2026-12-11 03:47:15 | [MetaFrm.Service.FirebaseAdminService.net11.0](https://www.nuget.org/packages/MetaFrm.Service.FirebaseAdminService.net11.0) | 11.0.1 | dsun | Meta Framework (Multi platform & Meta management) |
| 2026-12-11 03:49:27 | [OpenMeteo.OmFiles.dotnet](https://www.nuget.org/packages/OpenMeteo.OmFiles.dotnet) | 0.1.0 | colinnuk | Pure C# reader for Open-Meteo OM files, locally or straight from the Open-Meteo… |
| 2026-12-11 03:51:46 | [MetaFrm.Service.RabbitMQConsumer.net11.0](https://www.nuget.org/packages/MetaFrm.Service.RabbitMQConsumer.net11.0) | 11.0.1 | dsun | Meta Framework (Multi platform & Meta management) |
| 2026-12-11 03:57:01 | [MetaFrm.Service.RabbitMQProducer.net11.0](https://www.nuget.org/packages/MetaFrm.Service.RabbitMQProducer.net11.0) | 11.0.1 | dsun | Meta Framework (Multi platform & Meta management) |
| 2026-12-11 03:59:11 | [MYear.ODA.Adapter.SQLite2](https://www.nuget.org/packages/MYear.ODA.Adapter.SQLite2) | 3.0.2 | Robin.zhu | MYear.ODA.Adapter.SQLite2 是 MYear.ODA ORM的组件，利用System.Data.SQLite作驱动用于访问 SQLite… |
| 2026-12-11 04:04:47 | [Zlink.NetworkSync](https://www.nuget.org/packages/Zlink.NetworkSync) | 0.36.1 | zlink | Managed client for tick-based input and object snapshots over ZLink STREAM. |
| 2026-12-11 04:12:08 | [Shiny.AirPlay](https://www.nuget.org/packages/Shiny.AirPlay) | 7.3.0 | Allan Ritchie | Shiny AirPlay - discover AirPlay devices, stream audio (your own PCM or the who… |
| 2026-12-11 04:13:08 | [Zlink.Framework.Locations.Postgresql](https://www.nuget.org/packages/Zlink.Framework.Locations.Postgresql) | 0.36.1 | Zlink.Framework.Locations.Pos… | Official PostgreSQL Location and Relocation Store provider. |
| 2026-12-11 04:13:10 | [zlink-location-postgresql-admin](https://www.nuget.org/packages/zlink-location-postgresql-admin) | 0.36.1 | Zlink.Framework.Locations.Pos… | PostgreSQL Store schema, clock and expiry manager. |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
