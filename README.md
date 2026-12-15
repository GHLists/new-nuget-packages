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

## Latest list — 2026-12-15 19:19 UTC

New packages created between 2026-12-15 18:20 UTC and 2026-12-15 19:19 UTC.

[Full CSV](data/new-nuget-packages-2026-12-15T19-19-44-18681Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-15 18:39:39 | [Vlitz.Recording.Conformance](https://www.nuget.org/packages/Vlitz.Recording.Conformance) | 0.6.36 | Vlitz | The experience recording conformance suite: checks a game's recording manifest… |
| 2026-12-15 18:39:50 | [Vlitz.Recording.Contract](https://www.nuget.org/packages/Vlitz.Recording.Contract) | 0.6.36 | Vlitz | The experience recording contract: its JSON Schemas and validator, the manifest… |
| 2026-12-15 18:44:29 | [LindeId.Connector.Contracts](https://www.nuget.org/packages/LindeId.Connector.Contracts) | 2.0.0 | Linde ID | Contratos Protobuf y tipos gRPC para el intercambio de solicitudes y resultados… |
| 2026-12-15 18:44:32 | [LindeId.Connector](https://www.nuget.org/packages/LindeId.Connector) | 2.0.0 | Linde ID | SDK para conectar aplicaciones .NET 10 con Linde ID mediante gRPC saliente o RE… |
| 2026-12-15 18:52:34 | [NanoByte.Common.EtoForms.Mac](https://www.nuget.org/packages/NanoByte.Common.EtoForms.Mac) | 3.8.0 | Bastian Eicher | Builds upon NanoByte.Common.EtoForms and adds native macOS implementations and… |
| 2026-12-15 18:52:35 | [NanoByte.Common.EtoForms.Gtk](https://www.nuget.org/packages/NanoByte.Common.EtoForms.Gtk) | 3.8.0 | Bastian Eicher | Builds upon NanoByte.Common.EtoForms and adds native GTK implementations and st… |
| 2026-12-15 18:52:35 | [NanoByte.Common.EtoForms.WinForms](https://www.nuget.org/packages/NanoByte.Common.EtoForms.WinForms) | 3.8.0 | Bastian Eicher | Builds upon NanoByte.Common.EtoForms and adds native Windows Forms implementati… |
| 2026-12-15 18:56:37 | [MasonLab.SharedKernel](https://www.nuget.org/packages/MasonLab.SharedKernel) | 0.1.0 | MasonLab | Base entity types and domain events for .NET domain models: id, audit and soft-… |
| 2026-12-15 18:59:11 | [NetCoreBackend.NArchitecture.Core.RateLimiting](https://www.nuget.org/packages/NetCoreBackend.NArchitecture.Core.RateLimiting) | 1.0.0 | Caner Demirkol, Contributors | Provide rate limiting whose values change at run time: a shared Redis counter f… |
| 2026-12-15 19:06:30 | [Dwekat.Praytime.Client](https://www.nuget.org/packages/Dwekat.Praytime.Client) | 0.1.0 | Praytime.Client | Server-side .NET client for the Praytime prayer times API. |
| 2026-12-15 19:12:47 | [PlugsterNet](https://www.nuget.org/packages/PlugsterNet) | 1.0.0 | David Scheliga | ASP.NET plugin framework |
| 2026-12-15 19:13:27 | [Gefvert.Cfgc.Build](https://www.nuget.org/packages/Gefvert.Cfgc.Build) | 0.1.0 | Mats Gefvert | Compiles cfgc .def.yaml/.def.json files on build, and copies the compiled .conf… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
