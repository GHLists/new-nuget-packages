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

## Latest list — 2026-12-12 01:19 UTC

New packages created between 2026-12-12 00:20 UTC and 2026-12-12 01:19 UTC.

[Full CSV](data/new-nuget-packages-2026-12-12T01-19-53-514459Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-12 00:23:14 | [SmartAssociates.SmartWire](https://www.nuget.org/packages/SmartAssociates.SmartWire) | 0.2.14 | Smart Associates Limited | Smart Associates pure .NET ADO.NET driver for IBM Netezza (NPS): the NPS wire p… |
| 2026-12-12 00:27:33 | [ITBees.PlusRecordings](https://www.nuget.org/packages/ITBees.PlusRecordings) | 8.0.1 | ITBees | Connector to the REST API of the Plus call recording service (VREC, nagrywanie.… |
| 2026-12-12 00:34:49 | [SlavRim.ModSdk](https://www.nuget.org/packages/SlavRim.ModSdk) | 0.1.0 | SlavRim | MSBuild SDK for building multi-version RimWorld mods. |
| 2026-12-12 00:34:50 | [SlavRim.ModTool](https://www.nuget.org/packages/SlavRim.ModTool) | 0.1.0 | SlavRim | Command-line tooling for building, deploying, and packaging multi-version RimWo… |
| 2026-12-12 00:41:11 | [FluentCMS.Generators](https://www.nuget.org/packages/FluentCMS.Generators) | 1.0.0 | FluentCMS | The FluentCMS source generator: typed filter and sort builders for the content… |
| 2026-12-12 00:41:12 | [FluentCMS.Client](https://www.nuget.org/packages/FluentCMS.Client) | 1.0.0 | FluentCMS | A minimal typed HTTP client for FluentCMS: Delivery reads, content management,… |
| 2026-12-12 00:41:12 | [FluentCMS.Plugins.Abstractions](https://www.nuget.org/packages/FluentCMS.Plugins.Abstractions) | 1.0.0 | FluentCMS | The plugin contracts that need EF Core or ASP.NET Core: model contributors, mig… |
| 2026-12-12 00:41:13 | [FluentCMS.Plugins.Webhooks](https://www.nuget.org/packages/FluentCMS.Plugins.Webhooks) | 1.0.0 | FluentCMS | Webhooks for FluentCMS: signed deliveries of content and cache events, with ret… |
| 2026-12-12 00:41:13 | [FluentCMS.Plugins.Media.S3](https://www.nuget.org/packages/FluentCMS.Plugins.Media.S3) | 1.0.0 | FluentCMS | Media storage for FluentCMS on Amazon S3 and S3-compatible services, with priva… |
| 2026-12-12 00:41:14 | [FluentCMS.Data.SqlServer](https://www.nuget.org/packages/FluentCMS.Data.SqlServer) | 1.0.0 | FluentCMS | The SQL Server data provider for FluentCMS: storage conventions, JSON filters,… |
| 2026-12-12 00:41:14 | [FluentCMS.Templates](https://www.nuget.org/packages/FluentCMS.Templates) | 1.0.0 | FluentCMS | The dotnet new templates for FluentCMS: an API host with the admin (fluentcms),… |
| 2026-12-12 00:41:15 | [FluentCMS.Plugins.GraphQL](https://www.nuget.org/packages/FluentCMS.Plugins.GraphQL) | 1.0.0 | FluentCMS | GraphQL for FluentCMS: queries, mutations and limits generated from the content… |
| 2026-12-12 00:41:15 | [FluentCMS.Analyzers](https://www.nuget.org/packages/FluentCMS.Analyzers) | 1.0.0 | FluentCMS | The FluentCMS analyzers: the rules of schema validation for the schema attribut… |
| 2026-12-12 00:41:16 | [FluentCMS.Sdk](https://www.nuget.org/packages/FluentCMS.Sdk) | 1.0.0 | FluentCMS | The public contract for FluentCMS plugins and host code: interfaces, attributes… |
| 2026-12-12 00:41:16 | [FluentCMS.Core](https://www.nuget.org/packages/FluentCMS.Core) | 1.0.0 | FluentCMS | The engine of FluentCMS and its HTTP surfaces: schema, content, versions, publi… |
| 2026-12-12 00:41:17 | [FluentCMS.Admin.Hosting](https://www.nuget.org/packages/FluentCMS.Admin.Hosting) | 1.0.0 | FluentCMS | Serves the FluentCMS admin from an ASP.NET Core host: the prebuilt first-party… |
| 2026-12-12 00:41:18 | [FluentCMS.Testing](https://www.nuget.org/packages/FluentCMS.Testing) | 1.0.0 | FluentCMS | The FluentCMS test host: an instance on SQLite with a clock the test sets, and… |
| 2026-12-12 00:41:18 | [FluentCMS.Data.Sqlite](https://www.nuget.org/packages/FluentCMS.Data.Sqlite) | 1.0.0 | FluentCMS | The SQLite data provider for FluentCMS: storage conventions, JSON filters, job… |
| 2026-12-12 00:41:19 | [FluentCMS.Plugins.Mcp](https://www.nuget.org/packages/FluentCMS.Plugins.Mcp) | 1.0.0 | FluentCMS | The Model Context Protocol server of FluentCMS: Streamable HTTP at /mcp, with t… |
| 2026-12-12 00:41:19 | [FluentCMS.Plugins.AiAssist](https://www.nuget.org/packages/FluentCMS.Plugins.AiAssist) | 1.0.0 | FluentCMS | AI assist for FluentCMS: opt-in actions on fields that answer suggestions, over… |
| 2026-12-12 00:41:20 | [FluentCMS.Plugins.Search](https://www.nuget.org/packages/FluentCMS.Plugins.Search) | 1.0.0 | FluentCMS | Full-text search for FluentCMS: an index of the fields marked Searchable, on Po… |
| 2026-12-12 00:41:20 | [FluentCMS.Data.PostgreSql](https://www.nuget.org/packages/FluentCMS.Data.PostgreSql) | 1.0.0 | FluentCMS | The PostgreSQL data provider for FluentCMS: storage conventions, JSON filters,… |
| 2026-12-12 00:41:21 | [FluentCMS.Admin.Abstractions](https://www.nuget.org/packages/FluentCMS.Admin.Abstractions) | 1.0.0 | FluentCMS | The contract of a FluentCMS admin half: the manifest, the contribution attribut… |
| 2026-12-12 00:41:21 | [FluentCMS.Plugins.Media.AzureBlob](https://www.nuget.org/packages/FluentCMS.Plugins.Media.AzureBlob) | 1.0.0 | FluentCMS | Media storage for FluentCMS on Azure Blob Storage, with a private container. |
| 2026-12-12 00:41:22 | [FluentCMS.Cli](https://www.nuget.org/packages/FluentCMS.Cli) | 1.0.0 | FluentCMS | The fluentcms command-line tool. |
| 2026-12-12 00:41:23 | [FluentCMS.Plugins.MultiSite](https://www.nuget.org/packages/FluentCMS.Plugins.MultiSite) | 1.0.0 | FluentCMS | Multi-site for FluentCMS: sites beyond the default one, and the host names that… |
| 2026-12-12 00:41:24 | [FluentCMS.Plugins.Media](https://www.nuget.org/packages/FluentCMS.Plugins.Media) | 1.0.0 | FluentCMS | Media for FluentCMS: folders, uploads checked by their bytes, metadata per loca… |
| 2026-12-12 00:52:40 | [AllenNeuralDynamics.Rendering](https://www.nuget.org/packages/AllenNeuralDynamics.Rendering) | 0.1.0 | Bruno Cruz | A bonsai package with display calibration and rendering workflows (BonVision) u… |
| 2026-12-12 00:54:56 | [AllenNeuralDynamics.Video](https://www.nuget.org/packages/AllenNeuralDynamics.Video) | 0.1.0 | Bruno Cruz | A bonsai package for camera acquisition and video logging used in AIND experime… |
| 2026-12-12 00:54:57 | [AllenNeuralDynamics.Video.Design](https://www.nuget.org/packages/AllenNeuralDynamics.Video.Design) | 0.1.0 | Bruno Cruz | A bonsai design package with the ImGui camera visualizer used in AIND experimen… |
| 2026-12-12 00:55:06 | [AllenNeuralDynamics.AindManipulator.Design](https://www.nuget.org/packages/AllenNeuralDynamics.AindManipulator.Design) | 0.5.0 | Bruno Cruz | A bonsai design package with the user interface for the AIND manipulator. |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
