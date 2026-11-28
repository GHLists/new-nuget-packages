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

## Latest list — 2026-11-28 18:22 UTC

New packages created between 2026-11-28 17:19 UTC and 2026-11-28 18:22 UTC.

[Full CSV](data/new-nuget-packages-2026-11-28T18-22-00-451921Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-11-28 17:43:01 | [CosmicChimps.Aspire.Hosting.Dokploy](https://www.nuget.org/packages/CosmicChimps.Aspire.Hosting.Dokploy) | 17.0.0 | Cosmic Chimps | Dokploy deployment integration for Aspire — deploys each Aspire service as an i… |
| 2026-11-28 17:53:15 | [MyAgents.Runtime.Workers.Postgres](https://www.nuget.org/packages/MyAgents.Runtime.Workers.Postgres) | 1.3.0 | Michspirit99 | MyAgents — A .NET agent orchestration framework built on Microsoft.Extensions.A… |
| 2026-11-28 17:53:15 | [MyAgents.Memory.Postgres](https://www.nuget.org/packages/MyAgents.Memory.Postgres) | 1.3.0 | Michspirit99 | MyAgents — A .NET agent orchestration framework built on Microsoft.Extensions.A… |
| 2026-11-28 17:55:50 | [Sufficit.Graphics.Physics](https://www.nuget.org/packages/Sufficit.Graphics.Physics) | 1.0.5 | Sufficit | Character physics for Sufficit.Graphics: body segment masses, centre of mass, d… |
| 2026-11-28 17:55:51 | [Sufficit.Graphics.Formats.Obj](https://www.nuget.org/packages/Sufficit.Graphics.Formats.Obj) | 1.0.5 | Sufficit | Wavefront OBJ and MTL reader for Sufficit.Graphics, including PBR MTL extension… |
| 2026-11-28 17:55:52 | [Sufficit.Graphics.Formats.Gltf](https://www.nuget.org/packages/Sufficit.Graphics.Formats.Gltf) | 1.0.5 | Sufficit | glTF 2.0 and GLB reader and GLB writer for Sufficit.Graphics. Supports skins, m… |
| 2026-11-28 17:55:52 | [Sufficit.Graphics](https://www.nuget.org/packages/Sufficit.Graphics) | 1.0.5 | Sufficit | Backend-independent 3D scene model for .NET: scene graph, meshes, PBR materials… |
| 2026-11-28 17:55:53 | [Sufficit.Graphics.Cli](https://www.nuget.org/packages/Sufficit.Graphics.Cli) | 1.0.5 | Sufficit | Command-line tool for Sufficit.Graphics: inspect glTF/GLB/OBJ assets and conver… |
| 2026-11-28 17:55:54 | [Sufficit.Graphics.Babylon](https://www.nuget.org/packages/Sufficit.Graphics.Babylon) | 1.0.5 | Sufficit | Babylon.js backend for Sufficit.Graphics in Blazor: mirrors a C# scene (meshes,… |
| 2026-11-28 18:01:13 | [InMemoryAws](https://www.nuget.org/packages/InMemoryAws) | 2.0.0 | Just Eat Takeaway.com | An in-memory emulator of AWS SQS, SNS, EventBridge and DynamoDB for fast tests… |
| 2026-11-28 18:10:36 | [Phares.Helper.Folder.File](https://www.nuget.org/packages/Phares.Helper.Folder.File) | 11.0.100.450 | Mike Phares | Package Description |
| 2026-11-28 18:15:43 | [Everlong.ModFlux](https://www.nuget.org/packages/Everlong.ModFlux) | 0.4.4 | Richard Zheng | ModFlux — a compile-time-first Modbus client: a symbol table declares each regi… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
