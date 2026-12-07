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

## Latest list — 2026-12-07 18:20 UTC

New packages created between 2026-12-07 17:19 UTC and 2026-12-07 18:20 UTC.

[Full CSV](data/new-nuget-packages-2026-12-07T18-20-01-67247Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-07 17:27:21 | [AgriSharp.IsoXml](https://www.nuget.org/packages/AgriSharp.IsoXml) | 0.1.0 | FantasyTeddy | Read, write, convert and validate ISOXML (ISO 11783-10) task data. |
| 2026-12-07 17:29:55 | [PgInline](https://www.nuget.org/packages/PgInline) | 0.1.2 | Alexey Shirshov | Native in-process PostgreSQL for .NET. |
| 2026-12-07 17:49:39 | [Fuaran.Modelling.Compute](https://www.nuget.org/packages/Fuaran.Modelling.Compute) | 0.8.0 | Andrew J. Willshire | A Fuaran.Modelling dialect whose specification is a Fuaran.Compute fit: the tra… |
| 2026-12-07 17:52:32 | [Fuaran.Transport](https://www.nuget.org/packages/Fuaran.Transport) | 0.1.1 | Andrew J. Willshire | Fuaran.Transport: the HTTP seam, declared once. A host-agnostic request and res… |
| 2026-12-07 18:03:36 | [Soenneker.Cryptography.Vapid](https://www.nuget.org/packages/Soenneker.Cryptography.Vapid) | 11.0.1 | Jake Soenneker | Generates P-256 VAPID key pairs for Web Push. |
| 2026-12-07 18:07:09 | [NugetFix.Monet](https://www.nuget.org/packages/NugetFix.Monet) | 1.0.7 | Monet | Zieht NuGet.Packaging und NuGet.Protocol in Version 8. |
| 2026-12-07 18:08:21 | [Fuaran.RPC](https://www.nuget.org/packages/Fuaran.RPC) | 0.1.0 | Andrew J. Willshire | Fuaran.RPC: the contract runtime of the Fuaran.RPC invocation protocol. CallErr… |
| 2026-12-07 18:08:22 | [Fuaran.RPC.Client](https://www.nuget.org/packages/Fuaran.RPC.Client) | 0.1.0 | Andrew J. Willshire | Fuaran.RPC.Client: the send path of a Fuaran.RPC call over Fuaran.Transport. Fr… |
| 2026-12-07 18:08:23 | [Fuaran.RPC.Generator](https://www.nuget.org/packages/Fuaran.RPC.Generator) | 0.1.0 | Andrew J. Willshire | Fuaran.RPC.Generator: the contract generator of the Fuaran.RPC invocation proto… |
| 2026-12-07 18:08:23 | [Fuaran.RPC.MVU](https://www.nuget.org/packages/Fuaran.RPC.MVU) | 0.1.0 | Andrew J. Willshire | Fuaran.RPC.MVU: the calls of a Fuaran.RPC contract as effect values of a Fuaran… |
| 2026-12-07 18:08:24 | [Fuaran.RPC.Server](https://www.nuget.org/packages/Fuaran.RPC.Server) | 0.1.0 | Andrew J. Willshire | Fuaran.RPC.Server: the host-agnostic server core of the Fuaran.RPC core profile… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
