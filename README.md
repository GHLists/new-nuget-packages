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

## Latest list — 2026-12-27 16:22 UTC

New packages created between 2026-12-27 15:21 UTC and 2026-12-27 16:22 UTC.

[Full CSV](data/new-nuget-packages-2026-12-27T16-22-02-272441Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-27 15:24:42 | [Expressif.Sql](https://www.nuget.org/packages/Expressif.Sql) | 0.1.0 | Cédric L. Charlier | Translate analyzed Expressif predicates into provider-independent DubUrl.QueryM… |
| 2026-12-27 15:26:17 | [UnambitiousFx.Synapse.Outbox.DynamoDb](https://www.nuget.org/packages/UnambitiousFx.Synapse.Outbox.DynamoDb) | 3.13.0 | UnambitiousFx | A lightweight, performance-oriented library for building message-driven applica… |
| 2026-12-27 15:30:10 | [ServiceBusLite.Mcp](https://www.nuget.org/packages/ServiceBusLite.Mcp) | 0.2.0 | Tom Biddulph | Read-only local Service Bus Lite diagnostics over MCP stdio. |
| 2026-12-27 15:31:50 | [IspcSharp.Vulkan](https://www.nuget.org/packages/IspcSharp.Vulkan) | 2.0.0 | JayArrowz | Persistent Vulkan compute buffers and dispatch for IspcSharp generated SPIR-V k… |
| 2026-12-27 15:43:11 | [JsonSubTypes.Text.Json](https://www.nuget.org/packages/JsonSubTypes.Text.Json) | 1.0.0 | Emmanuel Counasse | Discriminated Json Subtypes Converter implementation for System.Text.Json |
| 2026-12-27 15:43:14 | [JsonSubTypes.Text.Json.Aot](https://www.nuget.org/packages/JsonSubTypes.Text.Json.Aot) | 1.0.0 | Emmanuel Counasse | Source generator emitting compiled subtype converters for JsonSubTypes.Text.Jso… |
| 2026-12-27 15:55:03 | [WoofWare.DeterministicCrypto](https://www.nuget.org/packages/WoofWare.DeterministicCrypto) | 0.1.1 | PatrickStevens | Not for protecting real secrets. Cryptographic algorithms as pure functions ove… |
| 2026-12-27 15:57:50 | [Lite.Addins](https://www.nuget.org/packages/Lite.Addins) | 1.5.0.1 | Xeno Innovations, Inc. | Lite.Addins is a framework for creating extensible applications, and for creati… |
| 2026-12-27 15:58:09 | [Lite.Addins.CecilReflector](https://www.nuget.org/packages/Lite.Addins.CecilReflector) | 1.5.0.1 | Xeno Innovations, Inc. | Scans assemblies for Lite.Addins extensions using Mono.Cecil without loading th… |
| 2026-12-27 15:58:21 | [Lite.Addins.Gui](https://www.nuget.org/packages/Lite.Addins.Gui) | 1.5.0.1 | Xeno Innovations, Inc. | GTK dialogs and widgets for browsing, installing and managing Lite.Addins exten… |
| 2026-12-27 15:58:32 | [Lite.Addins.GuiGtk3](https://www.nuget.org/packages/Lite.Addins.GuiGtk3) | 1.5.0.1 | Xeno Innovations, Inc. | GTK 3 user interface for browsing and managing Lite.Addins extensions and repos… |
| 2026-12-27 15:58:41 | [Lite.Addins.Setup](https://www.nuget.org/packages/Lite.Addins.Setup) | 1.5.0.1 | Xeno Innovations, Inc. | Lite.Addins is a framework for creating extensible applications, and for creati… |
| 2026-12-27 15:58:51 | [Lite.Addins.UtilTool](https://www.nuget.org/packages/Lite.Addins.UtilTool) | 1.5.0.1 | Xeno Innovations, Inc. | Command-line tool for managing Lite.Addins registries, add-in packages and repo… |
| 2026-12-27 16:00:16 | [Lsj.Core](https://www.nuget.org/packages/Lsj.Core) | 5.1.1 | Daniele Fusi | LSJ core. |
| 2026-12-27 16:00:18 | [Lsj.Migration](https://www.nuget.org/packages/Lsj.Migration) | 5.1.1 | Lsj.Migration | Package Description |
| 2026-12-27 16:00:19 | [Lsj.MySql](https://www.nuget.org/packages/Lsj.MySql) | 5.1.1 | Lsj.MySql | Package Description |
| 2026-12-27 16:00:20 | [Lsj.PgSql](https://www.nuget.org/packages/Lsj.PgSql) | 5.1.1 | Lsj.PgSql | Package Description |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
