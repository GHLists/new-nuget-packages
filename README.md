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

## Latest list — 2026-12-13 23:19 UTC

New packages created between 2026-12-13 22:21 UTC and 2026-12-13 23:19 UTC.

[Full CSV](data/new-nuget-packages-2026-12-13T23-19-27-528324Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-13 22:23:35 | [Zed.EntityFrameworkCore](https://www.nuget.org/packages/Zed.EntityFrameworkCore) | 2.0.0 | ztepsic | Zed.EntityFrameworkCore is a library for Entity FrameworkC ore support |
| 2026-12-13 22:43:11 | [Leal](https://www.nuget.org/packages/Leal) | 0.0.21 | Leal | Package Description |
| 2026-12-13 22:45:36 | [ManagedAlsa](https://www.nuget.org/packages/ManagedAlsa) | 1.0.0 | Tiglate Pileser III | Managed .NET playback output, device discovery, and PCM playback controls for A… |
| 2026-12-13 22:46:06 | [ZeroCSharp.HttpServer](https://www.nuget.org/packages/ZeroCSharp.HttpServer) | 0.24.0 | Zero C# contributors | Minimal HTTP APIs for native zero03 programs, with route parameters and source-… |
| 2026-12-13 22:46:17 | [ZeroCSharp.Check](https://www.nuget.org/packages/ZeroCSharp.Check) | 0.24.0 | Zero C# contributors | Check a C# or F# .NET project for porting to zero mode. |
| 2026-12-13 22:47:17 | [Simkl.NET](https://www.nuget.org/packages/Simkl.NET) | 0.1.0 | José Fariña | A .NET wrapper library for the Simkl API: AUTH V2 authentication and synchroniz… |
| 2026-12-13 22:47:17 | [Simkl.NET.HttpClientFactory](https://www.nuget.org/packages/Simkl.NET.HttpClientFactory) | 0.1.0 | José Fariña | A .NET wrapper library for the Simkl API: AUTH V2 authentication and synchroniz… |
| 2026-12-13 22:51:34 | [OssBrewers.Prism.Flowline.Testing](https://www.nuget.org/packages/OssBrewers.Prism.Flowline.Testing) | 1.1.0 | OSS Brewers | The rules every Prism.Flowline store must keep, written once and runnable again… |
| 2026-12-13 22:56:03 | [dsretenovic.monad.linux-arm64](https://www.nuget.org/packages/dsretenovic.monad.linux-arm64) | 2.2.5 | Duško Sretenović | watches what your machine is playing and logs it as a timeline |
| 2026-12-13 22:56:06 | [dsretenovic.monad.linux-x64](https://www.nuget.org/packages/dsretenovic.monad.linux-x64) | 2.2.5 | Duško Sretenović | watches what your machine is playing and logs it as a timeline |
| 2026-12-13 22:56:08 | [dsretenovic.monad.osx-arm64](https://www.nuget.org/packages/dsretenovic.monad.osx-arm64) | 2.2.5 | Duško Sretenović | watches what your machine is playing and logs it as a timeline |
| 2026-12-13 22:56:11 | [dsretenovic.monad.osx-x64](https://www.nuget.org/packages/dsretenovic.monad.osx-x64) | 2.2.5 | Duško Sretenović | watches what your machine is playing and logs it as a timeline |
| 2026-12-13 22:56:13 | [dsretenovic.monad.win-arm64](https://www.nuget.org/packages/dsretenovic.monad.win-arm64) | 2.2.5 | Duško Sretenović | watches what your machine is playing and logs it as a timeline |
| 2026-12-13 22:56:16 | [dsretenovic.monad.win-x64](https://www.nuget.org/packages/dsretenovic.monad.win-x64) | 2.2.5 | Duško Sretenović | watches what your machine is playing and logs it as a timeline |
| 2026-12-13 22:56:17 | [dsretenovic.monad](https://www.nuget.org/packages/dsretenovic.monad) | 2.2.5 | Duško Sretenović | watches what your machine is playing and logs it as a timeline |
| 2026-12-13 22:57:21 | [OfficeEngine](https://www.nuget.org/packages/OfficeEngine) | 0.1.0 | OfficeEngine contributors | Single-package distribution of OfficeEngine: create, read, edit and save Word (… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
