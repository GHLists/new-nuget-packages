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

## Latest list — 2026-12-19 13:23 UTC

New packages created between 2026-12-19 12:20 UTC and 2026-12-19 13:23 UTC.

[Full CSV](data/new-nuget-packages-2026-12-19T13-23-09-549904Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-19 12:27:01 | [NanoHttp.OpcUa](https://www.nuget.org/packages/NanoHttp.OpcUa) | 1.4.3 | cnefan31 | 基于 NanoHttp 传输层的 OPC UA 服务端库：UA-TCP 二进制协议、SecurityPolicy None、点位注册与数据更新、外部客户端读写… |
| 2026-12-19 12:28:45 | [S1kdTools.Schemas](https://www.nuget.org/packages/S1kdTools.Schemas) | 26.12.9622 | S1kdTools contributors | The official flat XML schemas of every S1000D issue hosted at s1000d.org (2.3,… |
| 2026-12-19 12:30:49 | [Codalus.Testing.Avalonia](https://www.nuget.org/packages/Codalus.Testing.Avalonia) | 1.0.0 | Codalus IDE contributors | Pictures of failed Avalonia.Headless tests (M74b): when an xUnit v3 test on Ava… |
| 2026-12-19 12:34:54 | [Escendit.Orleans.Streaming.Nats](https://www.nuget.org/packages/Escendit.Orleans.Streaming.Nats) | 10.4.2 | Escendit | Orleans stream provider for NATS JetStream. |
| 2026-12-19 12:48:58 | [GenericMcp.SqlServer](https://www.nuget.org/packages/GenericMcp.SqlServer) | 1.0.0 | Generic MCP Contributors | Generic read-only MCP server for SQL Server: AST-checked SELECT queries in roll… |
| 2026-12-19 12:55:06 | [GenericMcp.Keycloak](https://www.nuget.org/packages/GenericMcp.Keycloak) | 1.0.0 | Generic MCP Contributors | Generic MCP server for Keycloak 21+: groups, attributes (with post-write verifi… |
| 2026-12-19 12:55:20 | [GenericMcp.Elasticsearch](https://www.nuget.org/packages/GenericMcp.Elasticsearch) | 1.0.0 | Generic MCP Contributors | Generic read-only MCP server for Elasticsearch log search with strict target al… |
| 2026-12-19 12:55:41 | [GenericMcp.Camunda](https://www.nuget.org/packages/GenericMcp.Camunda) | 1.0.0 | Generic MCP Contributors | Generic MCP server for Camunda 7 and Camunda 8: request investigation, instance… |
| 2026-12-19 12:55:55 | [GenericMcp.ArcGis](https://www.nuget.org/packages/GenericMcp.ArcGis) | 1.0.0 | Generic MCP Contributors | Generic read-only MCP server for ArcGIS Server: service and layer inspection, a… |
| 2026-12-19 12:58:24 | [SmartHopper.ProviderSdk](https://www.nuget.org/packages/SmartHopper.ProviderSdk) | 1.0.0 | Marc Roca Musach + SmartHoppe… | Stable, MIT-licensed SDK for building SmartHopper AI provider plugins (e.g. Sma… |
| 2026-12-19 13:04:49 | [PolishInterest](https://www.nuget.org/packages/PolishInterest) | 1.0.0 | Michał Gołacki | Biblioteka do liczenia odsetek zgodnie z polskimi przepisami. |
| 2026-12-19 13:06:16 | [LicenseKey.Client](https://www.nuget.org/packages/LicenseKey.Client) | 1.0.0 | LicenseKey | Client library for the LicenseKey licensing platform: online and offline activa… |
| 2026-12-19 13:06:16 | [LicenseKey.Contracts](https://www.nuget.org/packages/LicenseKey.Contracts) | 1.0.0 | LicenseKey | Request/response contracts shared by the LicenseKey Web API and the LicenseKey… |
| 2026-12-19 13:07:31 | [CADability.LegacyBinary](https://www.nuget.org/packages/CADability.LegacyBinary) | 2.0.0 | FriendsOfCADability | Reads project files (cdb) in the binary format of CADability 1.x, which used th… |
| 2026-12-19 13:07:32 | [CADability.Printing.Gdi](https://www.nuget.org/packages/CADability.Printing.Gdi) | 2.0.0 | FriendsOfCADability | Prints the layouts of CADability with GDI+ (Windows only): GdiPrinting.Print(vi… |
| 2026-12-19 13:12:31 | [ExpansionStore.Templates](https://www.nuget.org/packages/ExpansionStore.Templates) | 1.0.0 | Hj | dotnet new templates for Expansion Store mods (SPT 4.1): a server mod with a ta… |
| 2026-12-19 13:12:53 | [ExpansionStore.Api](https://www.nuget.org/packages/ExpansionStore.Api) | 1.0.0 | Hj | Add tabs, cards, rules, sales, codes and tokens to the Expansion Store (SPT 4.1… |
| 2026-12-19 13:13:35 | [ValenceWorks.Rivetline.Cli](https://www.nuget.org/packages/ValenceWorks.Rivetline.Cli) | 1.0.0 | Valence Works | Build locked OCI distributions with Rivetline. |
| 2026-12-19 13:14:54 | [DylansTechStack.Pro.Tenancy.DataLoaders](https://www.nuget.org/packages/DylansTechStack.Pro.Tenancy.DataLoaders) | 0.35.0 | Dylan Snel | GreenDonut DataLoaders over Tenancy's services: seats, roles, units, invitation… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
