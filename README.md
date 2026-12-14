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

## Latest list — 2026-12-14 19:21 UTC

New packages created between 2026-12-14 18:19 UTC and 2026-12-14 19:21 UTC.

[Full CSV](data/new-nuget-packages-2026-12-14T19-21-47-248539Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-14 18:27:09 | [SBuild.Manifests](https://www.nuget.org/packages/SBuild.Manifests) | 4.0.0 | sabaka-chabaka | Manifest for SabakaBuild. |
| 2026-12-14 18:27:47 | [NuanceLabs.Net.LiveKit](https://www.nuget.org/packages/NuanceLabs.Net.LiveKit) | 0.1.1-preview | Matt Hurley | LiveKit room connector and transport for NuanceLabs.Net, built on Livekit.Rtc.D… |
| 2026-12-14 18:52:52 | [Belin.Cli](https://www.nuget.org/packages/Belin.Cli) | 2026.12.0 | CedX | Command line interface for common administrative tasks, such as database manage… |
| 2026-12-14 19:08:10 | [VikashKumar.XrmToolBox.DataverseActionStudio](https://www.nuget.org/packages/VikashKumar.XrmToolBox.DataverseActionStudio) | 1.2026.12.1 | Vikash Kumar | Dataverse Action Studio runs common Dataverse operations on one record through… |
| 2026-12-14 19:09:21 | [RA.Utilities.Yarp.UI.Blazor](https://www.nuget.org/packages/RA.Utilities.Yarp.UI.Blazor) | 10.0.0 | Redon Alla | Provides Blazor components for the RA.Utilities YARP (Yet Another Reverse Proxy… |
| 2026-12-14 19:11:25 | [SilverBullet.Parallelization](https://www.nuget.org/packages/SilverBullet.Parallelization) | 1.0.0 | SilverBullet Team | Parallel job processing for .NET with batch, channel, streaming, priority and p… |
| 2026-12-14 19:13:48 | [ConcurrencyGuard.EntityFrameworkCore](https://www.nuget.org/packages/ConcurrencyGuard.EntityFrameworkCore) | 1.0.14 | ranouf | EF Core model conventions and atomic optimistic concurrency integration. |
| 2026-12-14 19:13:49 | [ConcurrencyGuard.AspNetCore](https://www.nuget.org/packages/ConcurrencyGuard.AspNetCore) | 1.0.14 | ranouf | ASP.NET Core ETag and If-Match integration for EF Core. |
| 2026-12-14 19:13:51 | [ConcurrencyGuard.OpenApi](https://www.nuget.org/packages/ConcurrencyGuard.OpenApi) | 1.0.14 | ranouf | Endpoint-specific OpenAPI metadata for ConcurrencyGuard. |
| 2026-12-14 19:14:42 | [Autotouch](https://www.nuget.org/packages/Autotouch) | 0.1.0 | Autotouch AI | Official .NET SDK for Autotouch AI — AI-first sales engagement platform. |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
