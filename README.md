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

## Latest list — 2026-12-17 23:19 UTC

New packages created between 2026-12-17 22:22 UTC and 2026-12-17 23:19 UTC.

[Full CSV](data/new-nuget-packages-2026-12-17T23-19-00-295074Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-17 22:50:51 | [putzfrau](https://www.nuget.org/packages/putzfrau) | 0.1.0 | bytesize | Finds unused files, types, methods and properties in .NET solutions, inspired b… |
| 2026-12-17 23:01:46 | [MavLink.Net](https://www.nuget.org/packages/MavLink.Net) | 0.4.0-alpha001 | MavLink.Net contributors | MAVLink v2 for .NET, all packages: MavLink.Net.Core (span-based frame reader/wr… |
| 2026-12-17 23:01:47 | [MavLink.Net.ArduPilot](https://www.nuget.org/packages/MavLink.Net.ArduPilot) | 0.4.0-alpha001 | MavLink.Net contributors | ArduPilot support for MavLink.Net: ArduPilotController with flight-mode setting… |
| 2026-12-17 23:01:50 | [MavLink.Net.Dialects.Development](https://www.nuget.org/packages/MavLink.Net.Dialects.Development) | 0.4.0-alpha001 | MavLink.Net contributors | The MAVLink development.xml dialect for MavLink.Net: messages and commands prop… |
| 2026-12-17 23:01:52 | [MavLink.Net.Px4](https://www.nuget.org/packages/MavLink.Net.Px4) | 0.4.0-alpha001 | MavLink.Net contributors | PX4 support for MavLink.Net: Px4Controller with flight-mode setting and decodin… |
| 2026-12-17 23:02:13 | [LocalTelemetry.Core](https://www.nuget.org/packages/LocalTelemetry.Core) | 1.3.0 | Nicconike | Windows hardware telemetry library for CPU (Intel MSR and AMD SMN via PawnIO),… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
