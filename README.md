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

## Latest list — 2026-12-12 03:22 UTC

New packages created between 2026-12-12 02:20 UTC and 2026-12-12 03:22 UTC.

[Full CSV](data/new-nuget-packages-2026-12-12T03-22-01-00899Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-12 02:42:55 | [QClr.Sdk](https://www.nuget.org/packages/QClr.Sdk) | 0.1.0-preview | Allister Beharry | MSBuild project SDK for QCLR: C# programs for QNX on nanoCLR (netnano1.0) and M… |
| 2026-12-12 02:48:02 | [QClr.Runtime.Mono.Qnx](https://www.nuget.org/packages/QClr.Runtime.Mono.Qnx) | 0.1.0-preview | Allister Beharry | The Mono runtime for QNX 8 (x86_64 and aarch64) that QClr.Sdk deploys for net10… |
| 2026-12-12 02:48:28 | [QClr.Runtime.NanoClr.Qnx](https://www.nuget.org/packages/QClr.Runtime.NanoClr.Qnx) | 0.1.0-preview | Allister Beharry | The nanoCLR interpreter for QNX 8 (x86_64 and aarch64) that QClr.Sdk deploys fo… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
