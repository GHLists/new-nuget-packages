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

## Latest list — 2026-12-27 06:22 UTC

New packages created between 2026-12-27 05:22 UTC and 2026-12-27 06:22 UTC.

[Full CSV](data/new-nuget-packages-2026-12-27T06-22-02-158776Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-27 05:36:06 | [LeanFake](https://www.nuget.org/packages/LeanFake) | 0.1.0 | Paul DeVito | Test data for .NET with a source generator: immutable recipes, no reflection, N… |
| 2026-12-27 06:04:50 | [FAP5.Sops.linux-arm64](https://www.nuget.org/packages/FAP5.Sops.linux-arm64) | 1.0.1 | FAP5 | FAP5.Sops native runtime for linux-arm64. |
| 2026-12-27 06:04:54 | [FAP5.Sops.linux-musl-arm64](https://www.nuget.org/packages/FAP5.Sops.linux-musl-arm64) | 1.0.1 | FAP5 | FAP5.Sops native runtime for linux-musl-arm64. |
| 2026-12-27 06:04:58 | [FAP5.Sops.linux-musl-x64](https://www.nuget.org/packages/FAP5.Sops.linux-musl-x64) | 1.0.1 | FAP5 | FAP5.Sops native runtime for linux-musl-x64. |
| 2026-12-27 06:05:03 | [FAP5.Sops.linux-x64](https://www.nuget.org/packages/FAP5.Sops.linux-x64) | 1.0.1 | FAP5 | FAP5.Sops native runtime for linux-x64. |
| 2026-12-27 06:05:07 | [FAP5.Sops.win-arm64](https://www.nuget.org/packages/FAP5.Sops.win-arm64) | 1.0.1 | FAP5 | FAP5.Sops native runtime for win-arm64. |
| 2026-12-27 06:05:12 | [FAP5.Sops.win-x64](https://www.nuget.org/packages/FAP5.Sops.win-x64) | 1.0.1 | FAP5 | FAP5.Sops native runtime for win-x64. |
| 2026-12-27 06:09:01 | [Minori.MFoundation](https://www.nuget.org/packages/Minori.MFoundation) | 1.1.5 | mino-ri | F# foundations (for my personal use) |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
