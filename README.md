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

## Latest list — 2026-12-18 08:21 UTC

New packages created between 2026-12-18 07:22 UTC and 2026-12-18 08:21 UTC.

[Full CSV](data/new-nuget-packages-2026-12-18T08-21-49-311991Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-18 07:25:33 | [EmailLines](https://www.nuget.org/packages/EmailLines) | 26.12.9527 | Curiosity GmbH | Line-level email segmentation (header / body / footer and their quoted counterp… |
| 2026-12-18 07:26:15 | [rulic.win-arm64](https://www.nuget.org/packages/rulic.win-arm64) | 0.2.0 | Mayuki Sawatari | The rulic command: OCI (Docker) containers on Rulidot, each in a Linux micro-VM… |
| 2026-12-18 07:26:17 | [rulic.win-x64](https://www.nuget.org/packages/rulic.win-x64) | 0.2.0 | Mayuki Sawatari | The rulic command: OCI (Docker) containers on Rulidot, each in a Linux micro-VM… |
| 2026-12-18 07:26:19 | [Rulidot.Cli.win-arm64](https://www.nuget.org/packages/Rulidot.Cli.win-arm64) | 0.2.0 | Mayuki Sawatari | The rulidot command: boot Rulidot's Linux (aarch64 user space: Alpine, Debian o… |
| 2026-12-18 07:26:20 | [rulic.any](https://www.nuget.org/packages/rulic.any) | 0.2.0 | Mayuki Sawatari | The rulic command: OCI (Docker) containers on Rulidot, each in a Linux micro-VM… |
| 2026-12-18 07:26:22 | [Rulidot.Cli.linux-arm64](https://www.nuget.org/packages/Rulidot.Cli.linux-arm64) | 0.2.0 | Mayuki Sawatari | The rulidot command: boot Rulidot's Linux (aarch64 user space: Alpine, Debian o… |
| 2026-12-18 07:26:23 | [Rulidot.Cli.osx-arm64](https://www.nuget.org/packages/Rulidot.Cli.osx-arm64) | 0.2.0 | Mayuki Sawatari | The rulidot command: boot Rulidot's Linux (aarch64 user space: Alpine, Debian o… |
| 2026-12-18 07:26:26 | [rulic.osx-arm64](https://www.nuget.org/packages/rulic.osx-arm64) | 0.2.0 | Mayuki Sawatari | The rulic command: OCI (Docker) containers on Rulidot, each in a Linux micro-VM… |
| 2026-12-18 07:26:27 | [rulic.linux-x64](https://www.nuget.org/packages/rulic.linux-x64) | 0.2.0 | Mayuki Sawatari | The rulic command: OCI (Docker) containers on Rulidot, each in a Linux micro-VM… |
| 2026-12-18 07:26:28 | [Rulidot.Cli.any](https://www.nuget.org/packages/Rulidot.Cli.any) | 0.2.0 | Mayuki Sawatari | The rulidot command: boot Rulidot's Linux (aarch64 user space: Alpine, Debian o… |
| 2026-12-18 07:26:30 | [rulic.linux-arm64](https://www.nuget.org/packages/rulic.linux-arm64) | 0.2.0 | Mayuki Sawatari | The rulic command: OCI (Docker) containers on Rulidot, each in a Linux micro-VM… |
| 2026-12-18 07:26:31 | [Rulidot.Cli.win-x64](https://www.nuget.org/packages/Rulidot.Cli.win-x64) | 0.2.0 | Mayuki Sawatari | The rulidot command: boot Rulidot's Linux (aarch64 user space: Alpine, Debian o… |
| 2026-12-18 07:26:34 | [Rulidot.Cli.linux-x64](https://www.nuget.org/packages/Rulidot.Cli.linux-x64) | 0.2.0 | Mayuki Sawatari | The rulidot command: boot Rulidot's Linux (aarch64 user space: Alpine, Debian o… |
| 2026-12-18 07:27:56 | [SemanticCache.Extensions.AI.Redis](https://www.nuget.org/packages/SemanticCache.Extensions.AI.Redis) | 0.1.1 | Abhishek | Redis store for SemanticCache.Extensions.AI. Uses Redis vector search (KNN, cos… |
| 2026-12-18 07:28:56 | [Clipper2Sharp-Cancellable](https://www.nuget.org/packages/Clipper2Sharp-Cancellable) | 2.1.0 | Angus Johnson,Clipper2Sharp c… | Polygon Clipping and Offsetting library with CancellationToken support - a from… |
| 2026-12-18 07:30:54 | [Raitung.Documents](https://www.nuget.org/packages/Raitung.Documents) | 1.6.0 | Dariusz Parys | Open CII, UBL and hybrid PDF invoices, preserve the original XML and read the i… |
| 2026-12-18 07:34:09 | [SnappyMailKit](https://www.nuget.org/packages/SnappyMailKit) | 1.0.1 | Manoj | Snappy, lightweight, Native AOT email kit for .NET - the modern FluentEmail alt… |
| 2026-12-18 07:34:10 | [SnappyMailKit.MailKit](https://www.nuget.org/packages/SnappyMailKit.MailKit) | 1.0.1 | Manoj | MailKit 5.1+ SMTP transport adapter for SnappyMailKit - 1-line DI setup with ST… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
