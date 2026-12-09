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

## Latest list — 2026-12-09 17:19 UTC

New packages created between 2026-12-09 16:21 UTC and 2026-12-09 17:19 UTC.

[Full CSV](data/new-nuget-packages-2026-12-09T17-19-35-467082Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-09 16:21:58 | [Bevel.Git](https://www.nuget.org/packages/Bevel.Git) | 0.12.0 | Khalid Abuhakmeh | Opt-in git history for Bevel: created and last-modified dates, last commit SHA… |
| 2026-12-09 16:22:09 | [Wivaryn](https://www.nuget.org/packages/Wivaryn) | 0.1.0-preview | Wivaryn | NativeAOT-compatible system WebView hosting for console applications. |
| 2026-12-09 16:35:47 | [Microsoft.Agents.Hosting.AgentRunner](https://www.nuget.org/packages/Microsoft.Agents.Hosting.AgentRunner) | 1.10.90 | Microsoft | Hosts an Agents SDK registration-contract assembly on an authenticated loopback… |
| 2026-12-09 16:37:24 | [ForEach.Routing.TextInstructions](https://www.nuget.org/packages/ForEach.Routing.TextInstructions) | 1.2.0 | For-Each Smederevo | Turn-by-turn text for the steps of an OSRM v5 route (as a routing host of ForEa… |
| 2026-12-09 16:45:30 | [Kayo.Umbraco.HostedMcp](https://www.nuget.org/packages/Kayo.Umbraco.HostedMcp) | 17.0.0 | Kayo Digital | Lets a self-hosted Umbraco 17.3+ site sign in through a hosted Umbraco MCP Work… |
| 2026-12-09 16:48:46 | [TA.Utils.Logging.OpenTelemetry](https://www.nuget.org/packages/TA.Utils.Logging.OpenTelemetry) | 3.7.0 | Tim Long | Provides an OpenTelemetry implementation of an ILog logging service. |
| 2026-12-09 16:50:48 | [ForEach.Routing.Traffic.Datex2](https://www.nuget.org/packages/ForEach.Routing.Traffic.Datex2) | 0.1.0 | For-Each Smederevo | DATEX II version 3 SituationPublication parser for the ForEach.Routing.Traffic… |
| 2026-12-09 16:50:49 | [ForEach.Routing.Traffic.Abstractions](https://www.nuget.org/packages/ForEach.Routing.Traffic.Abstractions) | 0.1.0 | For-Each Smederevo | The contract of the ForEach.Routing.Traffic family: ITrafficService, ITrafficEv… |
| 2026-12-09 16:50:50 | [ForEach.Routing.Traffic.Cita](https://www.nuget.org/packages/ForEach.Routing.Traffic.Cita) | 0.1.0 | For-Each Smederevo | Event source lu-cita for the ForEach.Routing.Traffic family: the open DATEX II… |
| 2026-12-09 16:50:50 | [ForEach.Routing.Traffic.Brussels](https://www.nuget.org/packages/ForEach.Routing.Traffic.Brussels) | 0.1.0 | For-Each Smederevo | Event source be-brussels for the ForEach.Routing.Traffic family: the open GeoJS… |
| 2026-12-09 16:50:51 | [ForEach.Routing.Traffic.Flanders](https://www.nuget.org/packages/ForEach.Routing.Traffic.Flanders) | 0.1.0 | For-Each Smederevo | Event source be-flanders for the ForEach.Routing.Traffic family: the open DATEX… |
| 2026-12-09 16:50:52 | [ForEach.Routing.Traffic](https://www.nuget.org/packages/ForEach.Routing.Traffic) | 0.1.0 | For-Each Smederevo | The core of the ForEach.Routing.Traffic family: the in-memory event store with… |
| 2026-12-09 16:50:52 | [ForEach.Routing.Traffic.Ndw](https://www.nuget.org/packages/ForEach.Routing.Traffic.Ndw) | 0.1.0 | For-Each Smederevo | Event source nl-ndw for the ForEach.Routing.Traffic family: the open DATEX II v… |
| 2026-12-09 16:55:29 | [TOOLBOX_AFS](https://www.nuget.org/packages/TOOLBOX_AFS) | 1.7.0 | AUTO FUNSION SYSTEM, NGUYỄN T… | WPF HMI/SCADA Symbol Toolbox Controls (59 industrial symbols organized by equip… |
| 2026-12-09 17:08:22 | [AlibabaCloud.SDK.Drds20160506](https://www.nuget.org/packages/AlibabaCloud.SDK.Drds20160506) | 1.0.0 | Alibaba Cloud | Alibaba Cloud Distributed Relational Database Service (20160506) SDK Library fo… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
