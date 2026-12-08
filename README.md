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

## Latest list — 2026-12-08 04:21 UTC

New packages created between 2026-12-08 03:20 UTC and 2026-12-08 04:21 UTC.

[Full CSV](data/new-nuget-packages-2026-12-08T04-21-16-607205Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-08 03:24:51 | [Ebasoft.SolrCore.EntityDefaults](https://www.nuget.org/packages/Ebasoft.SolrCore.EntityDefaults) | 11.0.1 | Ebasoft | Connects EbaSoft.EntityDefaults entity setters to Ebasoft.SolrCore, so created… |
| 2026-12-08 03:32:11 | [DnZip.any](https://www.nuget.org/packages/DnZip.any) | 4.0.1 | neko3cs | A .NET CLI tool for creating and updating ZIP archives with Info-ZIP compatible… |
| 2026-12-08 03:32:12 | [DnZip.win-x64](https://www.nuget.org/packages/DnZip.win-x64) | 4.0.1 | neko3cs | A .NET CLI tool for creating and updating ZIP archives with Info-ZIP compatible… |
| 2026-12-08 03:33:54 | [SiliconTwin.RP2350.Validate](https://www.nuget.org/packages/SiliconTwin.RP2350.Validate) | 1.4.1 | Iván Montiel Cardona | Command-line runner that boots an RP2350 firmware image on the RP2350Sharp emul… |
| 2026-12-08 03:53:42 | [Pycom.Permissions](https://www.nuget.org/packages/Pycom.Permissions) | 0.1.0-alpha | Pycom | Pycom Permissions SDK — multi-tenant UI permissions: catalog sync, role grants,… |
| 2026-12-08 04:00:22 | [Microservice.Data](https://www.nuget.org/packages/Microservice.Data) | 1.0.0 | Huu Duoc Nguyen <duocitx@outl… | Microservice.Data provides Dapper-based data access abstractions, entity metada… |
| 2026-12-08 04:01:49 | [ZYC.CoreToolkit.Extensions.Persistence](https://www.nuget.org/packages/ZYC.CoreToolkit.Extensions.Persistence) | 4.0.8 | tomoko | ZYC.CoreToolkit is a set of internal utility libraries ⚙️ targeting .NET 10. It… |
| 2026-12-08 04:09:36 | [AppWeaver.Security](https://www.nuget.org/packages/AppWeaver.Security) | 1.0.0 | Team AppWeaver | AppWeaver Security Library in AppWeaver framework. |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
