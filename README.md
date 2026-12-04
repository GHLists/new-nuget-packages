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

## Latest list — 2026-12-04 00:19 UTC

New packages created between 2026-12-03 23:19 UTC and 2026-12-04 00:19 UTC.

[Full CSV](data/new-nuget-packages-2026-12-04T00-19-38-205906Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-03 23:33:33 | [CivilEngineering.Integrations.Data](https://www.nuget.org/packages/CivilEngineering.Integrations.Data) | 0.2.0 | Gravicode Studios (Kang Fadhi… | Storage adapters for CivilEngineering.Net: SQLite, PostgreSQL/PostGIS and DuckD… |
| 2026-12-03 23:33:42 | [CivilEngineering.Integrations.SemanticKernel](https://www.nuget.org/packages/CivilEngineering.Integrations.SemanticKernel) | 0.2.0 | Gravicode Studios (Kang Fadhi… | Semantic Kernel and Microsoft.Extensions.AI adapters for CivilEngineering.Net:… |
| 2026-12-03 23:34:18 | [CivilEngineering.Integrations.Mqtt](https://www.nuget.org/packages/CivilEngineering.Integrations.Mqtt) | 0.2.0 | Gravicode Studios (Kang Fadhi… | MQTTnet transport for CivilEngineering.Net digital twins: MQTT 3.1.1/5 with TLS… |
| 2026-12-03 23:34:19 | [CivilEngineering.Integrations.GeoPandas](https://www.nuget.org/packages/CivilEngineering.Integrations.GeoPandas) | 0.2.0 | Gravicode Studios (Kang Fadhi… | GeoPandas.Net bridge for CivilEngineering.Net: convert feature collections to a… |
| 2026-12-03 23:34:21 | [CivilEngineering.Cluster](https://www.nuget.org/packages/CivilEngineering.Cluster) | 0.2.0 | Gravicode Studios (Kang Fadhi… | Distributed simulation for CivilEngineering.Net: job model, scenario partitioni… |
| 2026-12-03 23:34:23 | [CivilEngineering.Integrations.Azure](https://www.nuget.org/packages/CivilEngineering.Integrations.Azure) | 0.2.0 | Gravicode Studios (Kang Fadhi… | Azure adapters for CivilEngineering.Net: Azure Digital Twins model and twin syn… |
| 2026-12-03 23:34:24 | [CivilEngineering.Integrations.NetTopologySuite](https://www.nuget.org/packages/CivilEngineering.Integrations.NetTopologySuite) | 0.2.0 | Gravicode Studios (Kang Fadhi… | NetTopologySuite adapter for CivilEngineering.Net: convert GIS geometries to an… |
| 2026-12-03 23:46:18 | [Kirora](https://www.nuget.org/packages/Kirora) | 0.1.0 | Kirora | The official .NET SDK for the Kirora API: manage contacts and lists, track even… |
| 2026-12-03 23:53:37 | [Faultline.Testing.Core](https://www.nuget.org/packages/Faultline.Testing.Core) | 1.3.0 | Brad Westness | Test-framework-agnostic multi-seed simulation runner, chaos profiles, fault swe… |
| 2026-12-03 23:54:47 | [Jbeast291.GoatLib.Generators](https://www.nuget.org/packages/Jbeast291.GoatLib.Generators) | 0.0.1 | Jbeast291 | Rosyln Generators for use with Jbeast291.GoatLib |
| 2026-12-04 00:03:18 | [LANCommander.Community.Server.RecompCatalog](https://www.nuget.org/packages/LANCommander.Community.Server.RecompCatalog) | 0.4.6 | Aaron Powell | Independent Quiver-compatible recompilation catalog browser and game importer f… |
| 2026-12-04 00:03:27 | [LANCommander.Community.Server.DiscordWebhook](https://www.nuget.org/packages/LANCommander.Community.Server.DiscordWebhook) | 0.1.1 | LANCommander Community contri… | Administrator-managed Discord event notifications for LANCommander servers. |
| 2026-12-04 00:03:32 | [LANCommander.Community.Server.Mcp](https://www.nuget.org/packages/LANCommander.Community.Server.Mcp) | 0.3.0 | aaronpowell | Administrator-only MCP catalog management for LANCommander servers. |
| 2026-12-04 00:03:47 | [SwiftFin.NET](https://www.nuget.org/packages/SwiftFin.NET) | 1.0.0 | Prasenjeet P. Bansode | C# library for parsing, modeling, building, and serializing SWIFT FIN (ISO 1502… |
| 2026-12-04 00:03:49 | [LANCommander.Community.Server.Quake3](https://www.nuget.org/packages/LANCommander.Community.Server.Quake3) | 0.1.0 | LANCommander Community contri… | Quake 3 Server Manager for LANCommander. |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
