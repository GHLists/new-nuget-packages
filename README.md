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

## Latest list — 2026-12-10 07:21 UTC

New packages created between 2026-12-10 06:20 UTC and 2026-12-10 07:21 UTC.

[Full CSV](data/new-nuget-packages-2026-12-10T07-21-45-092367Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-10 06:43:35 | [Flap.Plugins.Dotnet](https://www.nuget.org/packages/Flap.Plugins.Dotnet) | 0.1.1-beta1 | Devon Burriss | Plugin installers for Flap command line apps that need .NET: install a plugin f… |
| 2026-12-10 07:00:15 | [LonCom.Daq](https://www.nuget.org/packages/LonCom.Daq) | 1.0.0 | LonCom.Daq | Package Description |
| 2026-12-10 07:01:45 | [Sana25.Native](https://www.nuget.org/packages/Sana25.Native) | 0.0.1 | wenlee | Native C++20/CUDA P/Invoke .NET bindings for SANA-Video 2.5 (16.92B) Text-to-Au… |
| 2026-12-10 07:02:41 | [Compze.SystemCE](https://www.nuget.org/packages/Compze.SystemCE) | 0.1.0-beta | Lidbom Solutions AB | Small conveniences over .NET's base class library, each reading better than, or… |
| 2026-12-10 07:06:51 | [MEF.DEV.Common.AI](https://www.nuget.org/packages/MEF.DEV.Common.AI) | 1.1.0 | Natec | AI service contracts and A2A agent endpoints for the MEF.DEV platform. |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
