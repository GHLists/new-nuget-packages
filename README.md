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

## Latest list — 2026-12-05 14:22 UTC

New packages created between 2026-12-05 13:19 UTC and 2026-12-05 14:22 UTC.

[Full CSV](data/new-nuget-packages-2026-12-05T14-22-20-679334Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-05 13:21:03 | [LTRData.DiscUtils.DeduplicationRole](https://www.nuget.org/packages/LTRData.DiscUtils.DeduplicationRole) | 1.0.92 | Kenneth Bell,LordMike,Olof La… | Reads files optimized by the Windows Server Data Deduplication role from their… |
| 2026-12-05 13:23:15 | [LTRData.DiscUtils.ReFs](https://www.nuget.org/packages/LTRData.DiscUtils.ReFs) | 1.0.92 | Kenneth Bell,LordMike,Olof La… | Managed .NET support for reading ReFS 3.x filesystems (experimental, read-only). |
| 2026-12-05 13:41:59 | [Abstractions.Documentation.Packaging](https://www.nuget.org/packages/Abstractions.Documentation.Packaging) | 1.0.0 | Abstractions AS | What a documentation library of Abstractions.Documentation declares (its sectio… |
| 2026-12-05 13:51:08 | [Depz.Camera.Sdk](https://www.nuget.org/packages/Depz.Camera.Sdk) | 0.3.0 | DEPZ | The DEPZ stereo camera SDK for .NET and Unity: cameras, recordings, the depth p… |
| 2026-12-05 14:02:15 | [AgentKit.Fal](https://www.nuget.org/packages/AgentKit.Fal) | 0.1.15 | Lenka Scherfel | fal.ai's queue API (submit, status, result, cancel) as outcomes, never exceptio… |
| 2026-12-05 14:02:25 | [AgentKit.Storage](https://www.nuget.org/packages/AgentKit.Storage) | 0.1.15 | Lenka Scherfel | Presigned URLs for an S3-compatible bucket (AWS S3, Cloudflare R2, Tigris / Rai… |
| 2026-12-05 14:06:09 | [lightjunction](https://www.nuget.org/packages/lightjunction) | 0.5.2 | LIghtJUNction | Public-key export and local age and OpenPGP file encryption. |
| 2026-12-05 14:09:27 | [Abstractions.Conventions](https://www.nuget.org/packages/Abstractions.Conventions) | 1.0.0 | Abstractions AS | The conventions of the Abstractions repositories, as agent skills for Claude Co… |
| 2026-12-05 14:10:29 | [AgentKit.Postgres](https://www.nuget.org/packages/AgentKit.Postgres) | 0.1.15 | Lenka Scherfel | PostgreSQL building blocks for a service: an append-only guard (a trigger refus… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
