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

## Latest list — 2026-12-28 16:21 UTC

New packages created between 2026-12-28 15:21 UTC and 2026-12-28 16:21 UTC.

[Full CSV](data/new-nuget-packages-2026-12-28T16-21-24-063611Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-28 15:27:02 | [WebSocketLite.LitePack](https://www.nuget.org/packages/WebSocketLite.LitePack) | 22.2.0 | Kirill Prokopenko | LitePack serializer for WebSocketLite: reference it and services' requests, res… |
| 2026-12-28 15:41:35 | [FsNes.Core](https://www.nuget.org/packages/FsNes.Core) | 1.0.0 | zecl | A blazing fast, accurate NES / Famicom emulator core written in F#. |
| 2026-12-28 15:47:25 | [PaySignal](https://www.nuget.org/packages/PaySignal) | 0.4.0 | paysignal | Brings a payment provider's webhook into an ASP.NET Core app as neutral signals… |
| 2026-12-28 15:47:26 | [PaySignal.DynamoDb](https://www.nuget.org/packages/PaySignal.DynamoDb) | 0.4.0 | paysignal | Keeps PaySignal's delivery log, which its admin area lists, in a DynamoDB table… |
| 2026-12-28 15:54:52 | [EccentricWare.Web3.Auditing](https://www.nuget.org/packages/EccentricWare.Web3.Auditing) | 0.1.0 | EccentricBlock | Immutable, validated audit events, compact receipts and writers for EVM verific… |
| 2026-12-28 16:02:17 | [ZenMapper.Abstractions](https://www.nuget.org/packages/ZenMapper.Abstractions) | 0.1.0 | tkym | Dependency-free .NET contracts for ZenMapper. Share C# mapping profiles, IMappe… |
| 2026-12-28 16:02:19 | [ZenMapper](https://www.nuget.org/packages/ZenMapper) | 0.1.0 | tkym | C# object mapper for .NET 10 and .NET 11. Generate DTO maps, typed patches, Try… |
| 2026-12-28 16:02:21 | [ZenMapper.ZenValidation](https://www.nuget.org/packages/ZenMapper.ZenValidation) | 0.1.0 | tkym | Integrate ZenMapper with ZenValidation. Revalidate changed DTO properties and d… |
| 2026-12-28 16:02:23 | [ZenMapper.Zendiator](https://www.nuget.org/packages/ZenMapper.Zendiator) | 0.1.0 | tkym | Map Zendiator responses and IAsyncEnumerable streams using ZenMapper. Resolve t… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
