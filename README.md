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

## Latest list — 2026-12-02 21:21 UTC

New packages created between 2026-12-02 20:23 UTC and 2026-12-02 21:21 UTC.

[Full CSV](data/new-nuget-packages-2026-12-02T21-21-37-780438Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-02 20:24:45 | [BitMagic.X16Remote.Build](https://www.nuget.org/packages/BitMagic.X16Remote.Build) | 0.1.0 | Yazwh0 | Builds a BitMagic project in-process and keeps what a debugger needs: the files… |
| 2026-12-02 20:24:46 | [BitMagic.X16Remote.Tool](https://www.nuget.org/packages/BitMagic.X16Remote.Tool) | 0.1.0 | Yazwh0 | Debug programs on a real Commander X16 over its WiFi card from the command line… |
| 2026-12-02 20:24:47 | [BitMagic.X16Remote](https://www.nuget.org/packages/BitMagic.X16Remote) | 0.1.0 | Yazwh0 | Talks to the BitMagic X16 Remote debugger's stub on a real Commander X16 over i… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
