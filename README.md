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

## Latest list — 2027-01-02 13:22 UTC

New packages created between 2027-01-02 12:18 UTC and 2027-01-02 13:22 UTC.

[Full CSV](data/new-nuget-packages-2027-01-02T13-22-50-245361Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2027-01-02 12:19:41 | [TraceScout](https://www.nuget.org/packages/TraceScout) | 27.1.0 | vlytvynchyk | A password of yours was misused: has someone been on this Windows PC, and how c… |
| 2027-01-02 12:49:33 | [EarthBlend3D.Core](https://www.nuget.org/packages/EarthBlend3D.Core) | 1.0.241 | EarthBlend3D | Core scene, mesh, and geometry types and CPU-side algorithms for EarthBlend3D. |
| 2027-01-02 12:49:53 | [EarthBlend3D.Rendering](https://www.nuget.org/packages/EarthBlend3D.Rendering) | 1.0.241 | EarthBlend3D | DirectX 12 renderer for EarthBlend3D on Windows x64, with embedded HLSL shaders… |
| 2027-01-02 12:50:02 | [EarthBlend3D.Wpf](https://www.nuget.org/packages/EarthBlend3D.Wpf) | 1.0.241 | EarthBlend3D | Interactive DirectX 12 viewport for WPF, with 3D elements, cameras, lights and… |
| 2027-01-02 12:50:11 | [EarthBlend3D.Importers](https://www.nuget.org/packages/EarthBlend3D.Importers) | 1.0.241 | EarthBlend3D | Load OBJ and MTL, static glTF 2.0 and GLB models into EarthBlend3D scenes on Wi… |
| 2027-01-02 12:53:57 | [Arc56.Generated.nuts-and-bolts-dev.algonaut](https://www.nuget.org/packages/Arc56.Generated.nuts-and-bolts-dev.algonaut) | 1.0.1.2027010212 | nuts-and-bolts-dev | Generated ARC-56 Algorand smart-contract clients for nuts-and-bolts-dev/algonau… |
| 2027-01-02 12:58:07 | [Dvali.Orm.Authorization](https://www.nuget.org/packages/Dvali.Orm.Authorization) | 1.0.0 | Daviti Dvali | Registration, login and password reset endpoints with roles and JWT for ASP.NET… |
| 2027-01-02 13:01:35 | [getread](https://www.nuget.org/packages/getread) | 0.1.0 | getread | Official getread email API client for .NET. |
| 2027-01-02 13:05:27 | [AbacusBusinessSoftware.ServiceManagement](https://www.nuget.org/packages/AbacusBusinessSoftware.ServiceManagement) | 0.2.4 | ABACUS | ABACUS Service Management SDK module for .NET. |
| 2027-01-02 13:09:42 | [MetadataExtractor.Cli](https://www.nuget.org/packages/MetadataExtractor.Cli) | 2.10.0 | Drew Noakes | Read metadata from files on the command line. |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
