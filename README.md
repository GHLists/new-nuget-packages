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

## Latest list — 2026-12-15 20:19 UTC

New packages created between 2026-12-15 19:19 UTC and 2026-12-15 20:19 UTC.

[Full CSV](data/new-nuget-packages-2026-12-15T20-19-57-106668Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-15 19:35:54 | [Rulidot.Aspire.Hosting](https://www.nuget.org/packages/Rulidot.Aspire.Hosting) | 0.1.0 | Mayuki Sawatari | Run an Aspire AppHost's containers on Rulidot, with no Docker: builder.UseRulid… |
| 2026-12-15 19:35:55 | [Rulidot.Host](https://www.nuget.org/packages/Rulidot.Host) | 0.1.0 | Mayuki Sawatari | The host of Rulidot's Linux kernel: WASI, the kernel's CPUs and tasks, and its… |
| 2026-12-15 19:35:56 | [rulic](https://www.nuget.org/packages/rulic) | 0.1.0 | Mayuki Sawatari | The rulic command: OCI (Docker) containers on Rulidot, each in a Linux micro-VM… |
| 2026-12-15 19:35:56 | [Rulidot](https://www.nuget.org/packages/Rulidot) | 0.1.0 | Mayuki Sawatari | Linux on .NET: boot a Linux guest (aarch64 user space: Alpine, Debian or a Busy… |
| 2026-12-15 19:35:57 | [Rulidot.Runtime](https://www.nuget.org/packages/Rulidot.Runtime) | 0.1.0 | Mayuki Sawatari | The runtime of Rulidot: a WebAssembly-to-CIL compiler and the runtime that the… |
| 2026-12-15 19:35:57 | [MasonLab.DesignTokens](https://www.nuget.org/packages/MasonLab.DesignTokens) | 0.1.0 | MasonLab | Read W3C Design Tokens (DTCG 2025.10) in .NET and generate CSS, Tailwind, SCSS,… |
| 2026-12-15 19:35:58 | [Rulidot.Kernel](https://www.nuget.org/packages/Rulidot.Kernel) | 0.1.0 | Mayuki Sawatari | The Linux kernel that Rulidot runs: upstream unkernel's kernel (WebAssembly) bu… |
| 2026-12-15 19:35:58 | [MasonLab.DesignTokens.Tool](https://www.nuget.org/packages/MasonLab.DesignTokens.Tool) | 0.1.0 | MasonLab | The design-tokens command: generate CSS, Tailwind, SCSS, C#, TypeScript, XAML,… |
| 2026-12-15 19:35:59 | [Rulidot.Containers](https://www.nuget.org/packages/Rulidot.Containers) | 0.1.0 | Mayuki Sawatari | OCI (Docker) containers on Rulidot: pull linux/arm64 images, run each container… |
| 2026-12-15 19:35:59 | [Rulidot.Containers.DockerApi](https://www.nuget.org/packages/Rulidot.Containers.DockerApi) | 0.1.0 | Mayuki Sawatari | A Docker Engine API server over Rulidot.Containers, so that the docker CLI, Tes… |
| 2026-12-15 19:36:00 | [Rulidot.Testcontainers](https://www.nuget.org/packages/Rulidot.Testcontainers) | 0.1.0 | Mayuki Sawatari | Run Testcontainers' containers on Rulidot, with no Docker: referenced by a test… |
| 2026-12-15 19:36:01 | [Rulidot.Cli](https://www.nuget.org/packages/Rulidot.Cli) | 0.1.0 | Mayuki Sawatari | The rulidot command: boot Rulidot's Linux (aarch64 user space: Alpine, Debian o… |
| 2026-12-15 19:40:42 | [ETLBox.Aws.Storage](https://www.nuget.org/packages/ETLBox.Aws.Storage) | 3.12.0 | ETLBoxperts GmbH | This is the Tables connector for ETLBox. It supports working with Azure Table S… |
| 2026-12-15 19:41:07 | [ETLBox.Azure.Storage](https://www.nuget.org/packages/ETLBox.Azure.Storage) | 3.12.0 | ETLBoxperts GmbH | This is the Azure Blob Storage connector for ETLBox. It cd C:\Users\AndreasLenn… |
| 2026-12-15 19:41:43 | [Cadmus.Export.Json](https://www.nuget.org/packages/Cadmus.Export.Json) | 18.2.0 | Daniele Fusi | Cadmus export JSON components. |
| 2026-12-15 19:41:51 | [Cadmus.Api.Security](https://www.nuget.org/packages/Cadmus.Api.Security) | 18.2.0 | Daniele Fusi | Cadmus API security: security headers, HTTPS, CORS, forwarded headers, safe pro… |
| 2026-12-15 19:45:37 | [ETLBox.GoogleCloud.Storage](https://www.nuget.org/packages/ETLBox.GoogleCloud.Storage) | 3.12.0 | ETLBoxperts GmbH | This is the Tables connector for ETLBox. It supports working with Azure Table S… |
| 2026-12-15 19:45:53 | [MasonLab.Subscriptions.Polar](https://www.nuget.org/packages/MasonLab.Subscriptions.Polar) | 0.1.0 | MasonLab | Polar (polar.sh) payment provider for MasonLab.Subscriptions: hosted checkouts,… |
| 2026-12-15 19:45:53 | [MasonLab.Subscriptions.EntityFrameworkCore](https://www.nuget.org/packages/MasonLab.Subscriptions.EntityFrameworkCore) | 0.1.0 | MasonLab | EF Core storage for MasonLab.Subscriptions: one call maps plans, prices, subscr… |
| 2026-12-15 19:45:54 | [MasonLab.Subscriptions](https://www.nuget.org/packages/MasonLab.Subscriptions) | 0.1.0 | MasonLab | A subscription billing engine for .NET, without I/O: the subscription state mac… |
| 2026-12-15 19:57:39 | [AWSSDK.CODA](https://www.nuget.org/packages/AWSSDK.CODA) | 4.1.100 | Amazon Web Services | The Amazon Web Services SDK for .NET - AWS IAM CODA |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
