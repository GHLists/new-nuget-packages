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

## Latest list — 2026-12-22 12:20 UTC

New packages created between 2026-12-22 11:21 UTC and 2026-12-22 12:20 UTC.

[Full CSV](data/new-nuget-packages-2026-12-22T12-20-17-814051Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-22 11:21:48 | [Jxls.Extensions.DependencyInjection](https://www.nuget.org/packages/Jxls.Extensions.DependencyInjection) | 3.1.0 | Jxls.Net Contributors | Microsoft.Extensions.DependencyInjection integration for Jxls.Net (Jxls.Npoi). |
| 2026-12-22 11:27:14 | [JunitXml.TestLogger.GitFlic](https://www.nuget.org/packages/JunitXml.TestLogger.GitFlic) | 1.0.0 | EXAMS | VSTest JUnit XML logger that emits a single "testsuite" root element for GitFli… |
| 2026-12-22 11:29:36 | [Sphere10.Framework.Communications.Protocols](https://www.nuget.org/packages/Sphere10.Framework.Communications.Protocols) | 3.2.8 | Herman Schoenfeld | Network protocol implementations for Sphere10 Framework, built on the Communica… |
| 2026-12-22 11:29:45 | [Sphere10.Framework.Forms](https://www.nuget.org/packages/Sphere10.Framework.Forms) | 3.2.8 | Herman Schoenfeld | Bind, check, validate, prepare and store forms written in the Visual Renderer's… |
| 2026-12-22 11:33:19 | [ResulTus.Workflow](https://www.nuget.org/packages/ResulTus.Workflow) | 0.1.0 | ResulTus Contributors | ResulTus - High-performance Result Pattern library for .NET |
| 2026-12-22 11:34:31 | [Cratis.Showrunner.ControlRoom.Plane](https://www.nuget.org/packages/Cratis.Showrunner.ControlRoom.Plane) | 5.14.0 | Cratis | The control room control plane as a product part: the certificate authority and… |
| 2026-12-22 11:40:15 | [Qasimha.Sdk](https://www.nuget.org/packages/Qasimha.Sdk) | 0.1.0 | Qasimha | Server-side .NET SDK for the Qasimha merchant API: checkout sessions, orders, p… |
| 2026-12-22 11:43:58 | [Bergdahl.NewsbinPro.Client](https://www.nuget.org/packages/Bergdahl.NewsbinPro.Client) | 4.0.0 | Jonny Bergdahl | A .NET client for the Newsbin Pro remote control interface: search Usenet, load… |
| 2026-12-22 11:52:12 | [EccentricWare.Web3.RPC](https://www.nuget.org/packages/EccentricWare.Web3.RPC) | 0.1.0 | EccentricBlock | Allocation-free JSON-RPC 2.0 request codec for EVM nodes: fail-closed parsing o… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
