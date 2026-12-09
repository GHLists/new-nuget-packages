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

## Latest list — 2026-12-09 03:21 UTC

New packages created between 2026-12-09 02:19 UTC and 2026-12-09 03:21 UTC.

[Full CSV](data/new-nuget-packages-2026-12-09T03-21-14-219621Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-09 02:22:01 | [Sculdoc.Client](https://www.nuget.org/packages/Sculdoc.Client) | 0.4.0 | Supscale | Official .NET client of the Sculdoc API: generate PDF documents from versioned… |
| 2026-12-09 02:25:55 | [Tamp.Observer.Connector.AspNetCore](https://www.nuget.org/packages/Tamp.Observer.Connector.AspNetCore) | 0.2.0-alpha | Scott Singleton | tamp-observer connector for ASP.NET Core: thin OpenTelemetry wiring that export… |
| 2026-12-09 02:34:17 | [Eventium.Sdk](https://www.nuget.org/packages/Eventium.Sdk) | 0.1.0 | Titan Virtual Corp. | Official .NET client for the Eventium API. |
| 2026-12-09 02:47:09 | [Gt.IoTelemetry.CNC.Abstractions](https://www.nuget.org/packages/Gt.IoTelemetry.CNC.Abstractions) | 1.0.3 | Gt.IoTelemetry.CNC.Abstractio… | Package Description |
| 2026-12-09 02:47:10 | [Gt.IoTelemetry.CNC.Focas](https://www.nuget.org/packages/Gt.IoTelemetry.CNC.Focas) | 1.0.3 | Gt.IoTelemetry.CNC.Focas | Package Description |
| 2026-12-09 02:47:10 | [Gt.IoTelemetry.CNC.Googolt.TCPJsonLine](https://www.nuget.org/packages/Gt.IoTelemetry.CNC.Googolt.TCPJsonLine) | 1.0.3 | Gt.IoTelemetry.CNC.Googolt.TC… | Package Description |
| 2026-12-09 02:47:11 | [Gt.IoTelemetry.CNC.Mqtt](https://www.nuget.org/packages/Gt.IoTelemetry.CNC.Mqtt) | 1.0.3 | Gt.IoTelemetry.CNC.Mqtt | Package Description |
| 2026-12-09 02:47:11 | [Gt.IoTelemetry.CNC.NCLink](https://www.nuget.org/packages/Gt.IoTelemetry.CNC.NCLink) | 1.0.3 | Gt.IoTelemetry.CNC.NCLink | Package Description |
| 2026-12-09 02:47:12 | [Gt.IoTelemetry.CNC.SignalR](https://www.nuget.org/packages/Gt.IoTelemetry.CNC.SignalR) | 1.0.3 | Gt.IoTelemetry.CNC.SignalR | Package Description |
| 2026-12-09 02:47:12 | [Gt.IoTelemetry.CNC.Sinumerik](https://www.nuget.org/packages/Gt.IoTelemetry.CNC.Sinumerik) | 1.0.3 | Gt.IoTelemetry.CNC.Sinumerik | Package Description |
| 2026-12-09 02:47:13 | [Gt.IoTelemetry.CNC.Tongzhi](https://www.nuget.org/packages/Gt.IoTelemetry.CNC.Tongzhi) | 1.0.3 | Gt.IoTelemetry.CNC.Tongzhi | Package Description |
| 2026-12-09 02:55:27 | [DataNixieBroadcast](https://www.nuget.org/packages/DataNixieBroadcast) | 1.0.0 | makutamiserix,miserix13 | The broadcast router extension to the Nixie Actor framework. |
| 2026-12-09 03:10:05 | [Plugin.Maui.ScreenSecurity.Legacy](https://www.nuget.org/packages/Plugin.Maui.ScreenSecurity.Legacy) | 1.0.0 | FabriBertani | Safeguard your .NET MAUI app effortlessly by preventing content exposure, scree… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
