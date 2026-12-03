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

## Latest list — 2026-12-03 04:21 UTC

New packages created between 2026-12-03 03:19 UTC and 2026-12-03 04:21 UTC.

[Full CSV](data/new-nuget-packages-2026-12-03T04-21-18-865388Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-03 03:57:35 | [Ish.Harness](https://www.nuget.org/packages/Ish.Harness) | 0.1.0 | ISH Contributors | Native .NET bindings for the ISH agent runtime. |
| 2026-12-03 04:05:29 | [CanKit.Pro.CANopen.Cia408](https://www.nuget.org/packages/CanKit.Pro.CANopen.Cia408) | 1.5.0 | Dietmar Borgards | Proportional valves and hydrostatic transmissions for CANopen (CiA 408 v2.2.0).… |
| 2026-12-03 04:05:30 | [CanKit.Pro.CANopen.Cia401](https://www.nuget.org/packages/CanKit.Pro.CANopen.Cia401) | 1.5.0 | Dietmar Borgards | Generic digital and analog I/O modules for CANopen (CiA 401-1 v3.1.0). Includes… |
| 2026-12-03 04:12:25 | [M.Simple.Authorization.EntityFrameworkCore](https://www.nuget.org/packages/M.Simple.Authorization.EntityFrameworkCore) | 1.0.0.1 | Mr.Sunny | EF Core data scope filtering and optional authorization storage. |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
