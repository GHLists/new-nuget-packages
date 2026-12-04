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

## Latest list — 2026-12-04 01:29 UTC

New packages created between 2026-12-04 00:19 UTC and 2026-12-04 01:29 UTC.

[Full CSV](data/new-nuget-packages-2026-12-04T01-29-19-245981Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-04 00:23:02 | [BeaconAttraction](https://www.nuget.org/packages/BeaconAttraction) | 0.1.0 | Leandro Casuso Montero | Beacon attraction in geometric graphs: attracted sets, kernels and covers, with… |
| 2026-12-04 00:24:57 | [JSdotNet.AppDefaults.C4](https://www.nuget.org/packages/JSdotNet.AppDefaults.C4) | 1.0.16 | Job Schepers | Generates the container, component and code levels of a devbook C4 model from a… |
| 2026-12-04 00:56:44 | [AlvorKit.FFmpeg.Native](https://www.nuget.org/packages/AlvorKit.FFmpeg.Native) | 7.1.6.1 | AlvorKit.FFmpeg.Native | Stripped LGPL FFmpeg 7.1.6. 1 and AlvorKit C video facade binaries for win, lin… |
| 2026-12-04 00:56:47 | [AlvorKit.FFmpeg](https://www.nuget.org/packages/AlvorKit.FFmpeg) | 7.1.6.1 | AlvorKit.FFmpeg | Package Description |
| 2026-12-04 00:56:49 | [AlvorKit.FFmpeg.Backend](https://www.nuget.org/packages/AlvorKit.FFmpeg.Backend) | 7.1.6.1 | AlvorKit.FFmpeg.Backend | Package Description |
| 2026-12-04 00:57:53 | [Debtrak.Api](https://www.nuget.org/packages/Debtrak.Api) | 0.0.1 | Debtrak | .NET client for the Debtrak external integration API (/api/debtrak/v1). A Kiota… |
| 2026-12-04 01:08:06 | [BfresSharp](https://www.nuget.org/packages/BfresSharp) | 0.1.0 | Bladesaw Studios | Reader and writer for the Nintendo BFRES graphics archive format on Wii U and S… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
