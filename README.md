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

## Latest list — 2026-12-22 08:18 UTC

New packages created between 2026-12-22 07:22 UTC and 2026-12-22 08:18 UTC.

[Full CSV](data/new-nuget-packages-2026-12-22T08-18-58-205836Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-22 07:36:13 | [miniOrange.Umbraco.SCIM.Client](https://www.nuget.org/packages/miniOrange.Umbraco.SCIM.Client) | 18.0.0 | miniOrange Inc. | miniOrange Umbraco SCIM Client enables automated SCIM 2.0 user provisioning and… |
| 2026-12-22 07:37:59 | [X-Ray.Cgm](https://www.nuget.org/packages/X-Ray.Cgm) | 26.12.9777 | Curiosity GmbH | Dependency-free .NET library for Computer Graphics Metafiles (.cgm, ISO/IEC 863… |
| 2026-12-22 07:49:24 | [Sandy.Logger.Test](https://www.nuget.org/packages/Sandy.Logger.Test) | 1.0.0 | SandyLogger | Package Description |
| 2026-12-22 07:55:37 | [VanillaComponentsExpanded.ReferenceAssemblies](https://www.nuget.org/packages/VanillaComponentsExpanded.ReferenceAssemblies) | 2.1.6 | NotAlwaysTrue | Barotrauma compile-time references for Vanilla Components Expanded (VCE) on Win… |
| 2026-12-22 07:56:00 | [Synvro.Modulus.Cryptography](https://www.nuget.org/packages/Synvro.Modulus.Cryptography) | 3.4.0 | synvro | Post-quantum cryptography for Modulus: ML-KEM and ECDH hybrid key wrapping, ML-… |
| 2026-12-22 08:04:34 | [Bfs.Seed.Storage.Ftps](https://www.nuget.org/packages/Bfs.Seed.Storage.Ftps) | 0.12.0 | Black Forest Sentinel | Backups of the stores of Bfs.Seed.Storage on a file server over explicit FTPS. |
| 2026-12-22 08:04:36 | [Bfs.Seed.Storage.Testing](https://www.nuget.org/packages/Bfs.Seed.Storage.Testing) | 0.12.0 | Black Forest Sentinel | In-memory tables, blobs and queues for tests of apps that use the stores of Bfs… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
