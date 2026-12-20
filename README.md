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

## Latest list — 2026-12-20 14:22 UTC

New packages created between 2026-12-20 13:20 UTC and 2026-12-20 14:22 UTC.

[Full CSV](data/new-nuget-packages-2026-12-20T14-22-52-195355Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-20 13:23:24 | [Apache.Luovell](https://www.nuget.org/packages/Apache.Luovell) | 0.0.1-reservation | Luovell contributors | Temporary package ID reservation only. Contains no public API. Do not use in ap… |
| 2026-12-20 13:37:26 | [CredentialProvider.Pass](https://www.nuget.org/packages/CredentialProvider.Pass) | 0.2.0 | CredentialProvider.Pass | Package Description |
| 2026-12-20 13:39:17 | [MediaDepot.Client](https://www.nuget.org/packages/MediaDepot.Client) | 0.1.0 | Hisham Abdalla | Typed client for Media Depot, the shared media service (upload, confirm, get an… |
| 2026-12-20 13:41:28 | [NetEvolve.Schemas.Schematron](https://www.nuget.org/packages/NetEvolve.Schemas.Schematron) | 0.662.6 | NetEvolve, samtrion | Format-agnostic, span-based .NET libraries for reading, validating, and queryin… |
| 2026-12-20 13:41:29 | [NetEvolve.Schemas.XPath](https://www.nuget.org/packages/NetEvolve.Schemas.XPath) | 0.662.6 | NetEvolve, samtrion | Format-agnostic, span-based .NET libraries for reading, validating, and queryin… |
| 2026-12-20 13:41:30 | [NetEvolve.Schemas.Xml](https://www.nuget.org/packages/NetEvolve.Schemas.Xml) | 0.662.6 | NetEvolve, samtrion | Format-agnostic, span-based .NET libraries for reading, validating, and queryin… |
| 2026-12-20 13:41:31 | [NetEvolve.Schemas.DependencyInjection](https://www.nuget.org/packages/NetEvolve.Schemas.DependencyInjection) | 0.662.6 | NetEvolve, samtrion | Format-agnostic, span-based .NET libraries for reading, validating, and queryin… |
| 2026-12-20 13:41:31 | [NetEvolve.Schemas.Xsd](https://www.nuget.org/packages/NetEvolve.Schemas.Xsd) | 0.662.6 | NetEvolve, samtrion | Format-agnostic, span-based .NET libraries for reading, validating, and queryin… |
| 2026-12-20 13:42:42 | [Seqodometer](https://www.nuget.org/packages/Seqodometer) | 1.0.0 | Seqodometer Contributors | High-concurrency, stateless mixed-radix odometer dispenser and sequence code ge… |
| 2026-12-20 13:42:43 | [Seqodometer.Abstractions](https://www.nuget.org/packages/Seqodometer.Abstractions) | 1.0.0 | Seqodometer Contributors | High-concurrency, stateless mixed-radix odometer dispenser and sequence code ge… |
| 2026-12-20 13:42:44 | [Seqodometer.EntityFrameworkCore](https://www.nuget.org/packages/Seqodometer.EntityFrameworkCore) | 1.0.0 | Seqodometer Contributors | High-concurrency, stateless mixed-radix odometer dispenser and sequence code ge… |
| 2026-12-20 13:42:45 | [Seqodometer.Extensions.DependencyInjection](https://www.nuget.org/packages/Seqodometer.Extensions.DependencyInjection) | 1.0.0 | Seqodometer Contributors | High-concurrency, stateless mixed-radix odometer dispenser and sequence code ge… |
| 2026-12-20 13:47:14 | [ThePlaytestersCollective](https://www.nuget.org/packages/ThePlaytestersCollective) | 0.2.1 | Solurum Games | Upload and download private game builds and licensed shared assets for The Play… |
| 2026-12-20 14:03:00 | [OpenCvSharp5.runtime.android](https://www.nuget.org/packages/OpenCvSharp5.runtime.android) | 5.1.0.20261220-beta | shimat | CPU-only OpenCvSharp5 runtime for Android arm64-v8a and x86_64 |
| 2026-12-20 14:04:56 | [Inlay.WPF](https://www.nuget.org/packages/Inlay.WPF) | 2.0.3-preview | Lain_, TearLa | Provides converting with WPF geometries for Inlay library. |
| 2026-12-20 14:05:19 | [Inlay.IO.DXF](https://www.nuget.org/packages/Inlay.IO.DXF) | 2.0.3-preview | TearLa, Lain_ | Provides I/O of DXF drawings for Inlay library. |
| 2026-12-20 14:07:16 | [TcDogrula](https://www.nuget.org/packages/TcDogrula) | 1.0.1 | omerfatihozdemir3866-cyber | TC Kimlik numarası doğrulama |
| 2026-12-20 14:09:31 | [MTC.Microsoft.SqlHandler](https://www.nuget.org/packages/MTC.Microsoft.SqlHandler) | 1.0.0 | Microsoft.SqlHandler | Package Description |
| 2026-12-20 14:17:06 | [Orkeon.Forge](https://www.nuget.org/packages/Orkeon.Forge) | 1.6.0 | Orkeon Contributors | Experimental (ORKEXP011): the Orkeon forge and use-case gallery as a library -… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
