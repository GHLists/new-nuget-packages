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

## Latest list — 2026-12-02 19:20 UTC

New packages created between 2026-12-02 18:22 UTC and 2026-12-02 19:20 UTC.

[Full CSV](data/new-nuget-packages-2026-12-02T19-20-06-526949Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-02 18:23:59 | [Facepunch.Breen](https://www.nuget.org/packages/Facepunch.Breen) | 1.0.1 | Facepunch | A general-purpose, embeddable scripting language for .NET with C# syntax, compi… |
| 2026-12-02 18:26:34 | [NetCoreBackend.NArchitecture.Core.Realtime](https://www.nuget.org/packages/NetCoreBackend.NArchitecture.Core.Realtime) | 1.0.0 | Caner Demirkol, Contributors | Provide the real-time signal abstraction: tell a set of users that something ch… |
| 2026-12-02 18:26:38 | [NetCoreBackend.NArchitecture.Core.Realtime.SignalR](https://www.nuget.org/packages/NetCoreBackend.NArchitecture.Core.Realtime.SignalR) | 1.0.0 | Caner Demirkol, Contributors | Provide a SignalR hub, a sender and the hub-path access token reader for real-t… |
| 2026-12-02 18:37:24 | [OSDC.DotNetLibraries.Drilling.SimplifiedTransientModel](https://www.nuget.org/packages/OSDC.DotNetLibraries.Drilling.SimplifiedTransientModel) | 0.1.0 | NORCE Drilling and Well Model… | Coupled transient drilling model for drill-string mechanics, hydraulics, heat t… |
| 2026-12-02 18:43:13 | [NetworkInspector.Sources.Live](https://www.nuget.org/packages/NetworkInspector.Sources.Live) | 0.24.0 | DevAM | Cross-platform live network packet capture frame source for NetworkInspector ov… |
| 2026-12-02 18:49:49 | [Shirabe.Plugins.Packaging](https://www.nuget.org/packages/Shirabe.Plugins.Packaging) | 0.1.0 | zimavi | The manifest and package format of Shirabe plugins (.shplugin): read, check, pa… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
