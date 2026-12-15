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

## Latest list — 2026-12-15 05:21 UTC

New packages created between 2026-12-15 04:20 UTC and 2026-12-15 05:21 UTC.

[Full CSV](data/new-nuget-packages-2026-12-15T05-21-04-065101Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-15 04:38:30 | [Stunts.Extensions](https://www.nuget.org/packages/Stunts.Extensions) | 1.0.0-rc | Daniel Cazzulino | Synchronization, logging, metrics, tracing, data annotation, and guard behavior… |
| 2026-12-15 04:38:30 | [ManualStunts](https://www.nuget.org/packages/ManualStunts) | 1.0.0-rc | Daniel Cazzulino | An example of hand-coding stunts using the behavior pipeline directly. This is… |
| 2026-12-15 04:38:31 | [Stunts.CompiledProxy](https://www.nuget.org/packages/Stunts.CompiledProxy) | 1.0.0-rc | Daniel Cazzulino | An extensible source generator library for arbitrary stunt (a.k.a. dynamic prox… |
| 2026-12-15 04:53:50 | [SpiralLab.RealLink2](https://www.nuget.org/packages/SpiralLab.RealLink2) | 1.0.0 | (c)SpiralLAB (hcchoi@spiralla… | Build MQTT 5 clients for semiconductor and display equipment. Exchange JSON and… |
| 2026-12-15 04:54:01 | [SpiralLab.RealLink2.Gateway](https://www.nuget.org/packages/SpiralLab.RealLink2.Gateway) | 1.0.0 | (c)SpiralLAB (hcchoi@spiralla… | Connect industrial devices and factory hosts to RealLink2 MQTT topics. Map PLC… |
| 2026-12-15 05:06:44 | [Apick.Api](https://www.nuget.org/packages/Apick.Api) | 1.0.0 | APICK | Dependency-free .NET client for the APICK RESTful API: Korean business lookup,… |
| 2026-12-15 05:09:08 | [MartinsLog](https://www.nuget.org/packages/MartinsLog) | 1.0.0 | Martin R. Han | Light-weight C# library providing an ILogger abstraction, utility methods, simp… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
