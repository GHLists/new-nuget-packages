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

## Latest list — 2026-12-23 10:20 UTC

New packages created between 2026-12-23 09:20 UTC and 2026-12-23 10:20 UTC.

[Full CSV](data/new-nuget-packages-2026-12-23T10-20-14-20528Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-23 09:32:46 | [Pycom.Misa](https://www.nuget.org/packages/Pycom.Misa) | 0.1.0-alpha | Pycom | MISA AMIS Kế toán Open API v1 SDK cho các dịch vụ Pycom: client (token, save, g… |
| 2026-12-23 09:47:19 | [BBTRulesEngine.Connectors.Salesforce](https://www.nuget.org/packages/BBTRulesEngine.Connectors.Salesforce) | 6.5.0 | BBT | Il sistema Salesforce dei connettori di BBT Rules Engine: connessioni al CRM Sa… |
| 2026-12-23 09:47:21 | [BBTRulesEngine.Connectors.SqlServer](https://www.nuget.org/packages/BBTRulesEngine.Connectors.SqlServer) | 6.5.0 | BBT | Il sistema SQL Server dei connettori di BBT Rules Engine: connessioni a un data… |
| 2026-12-23 09:52:03 | [i28511.Hattrick.ApiTrick](https://www.nuget.org/packages/i28511.Hattrick.ApiTrick) | 2.0.0 | i28511 | Typed .NET 10 client for every Hattrick CHPP XML file (read providers and write… |
| 2026-12-23 09:58:09 | [X-Ray.Visio](https://www.nuget.org/packages/X-Ray.Visio) | 26.12.9847 | Curiosity GmbH | Reads Microsoft Visio drawings (.vsd, .vsdx, .vsdm, .vdx, and templates and ste… |
| 2026-12-23 10:10:21 | [Intility.JsonApiToolkit.Core](https://www.nuget.org/packages/Intility.JsonApiToolkit.Core) | 0.1.0 | Intility | Wire models, resource attribute, and resource classification shared by JsonApiT… |
| 2026-12-23 10:10:25 | [Intility.JsonApiToolkit.TypeGen](https://www.nuget.org/packages/Intility.JsonApiToolkit.TypeGen) | 0.1.0 | Intility | Generates TypeScript resource types from [JsonApiResource]-attributed C# models. |
| 2026-12-23 10:10:28 | [Intility.JsonApiToolkit.Client](https://www.nuget.org/packages/Intility.JsonApiToolkit.Client) | 0.1.0 | Intility | Client for JSON:API endpoints built with JsonApiToolkit. Query building and par… |
| 2026-12-23 10:11:30 | [Ringpine.Serilog](https://www.nuget.org/packages/Ringpine.Serilog) | 0.1.0 | Milvasoft | Serilog sink for Ringpine. |
| 2026-12-23 10:11:31 | [Ringpine.Extensions.Logging](https://www.nuget.org/packages/Ringpine.Extensions.Logging) | 0.1.0 | Milvasoft | Microsoft.Extensions.Logging provider for Ringpine. |
| 2026-12-23 10:11:32 | [Ringpine.Client](https://www.nuget.org/packages/Ringpine.Client) | 0.1.0 | Milvasoft | Background sender used by the Ringpine logging packages. |
| 2026-12-23 10:11:32 | [Ringpine.NLog](https://www.nuget.org/packages/Ringpine.NLog) | 0.1.0 | Milvasoft | NLog target for Ringpine. |
| 2026-12-23 10:12:28 | [CodeCrush.RemoteSerial.net](https://www.nuget.org/packages/CodeCrush.RemoteSerial.net) | 0.1.0 | CodeCrush | Virtual serial ports at the OS level for .NET: managed bindings over the Rust c… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
