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

## Latest list — 2026-12-30 17:21 UTC

New packages created between 2026-12-30 16:21 UTC and 2026-12-30 17:21 UTC.

[Full CSV](data/new-nuget-packages-2026-12-30T17-21-03-562751Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-30 16:21:57 | [Osdp.Pairing.Abstractions](https://www.nuget.org/packages/Osdp.Pairing.Abstractions) | 3.0.21 | Peter Lionel Jones | Package Description |
| 2026-12-30 16:22:24 | [Osdp.Pairing](https://www.nuget.org/packages/Osdp.Pairing) | 3.0.21 | Peter Lionel Jones | Package Description |
| 2026-12-30 16:35:47 | [Aion](https://www.nuget.org/packages/Aion) | 0.1.0 | rweritz | A high-performance time series library for .NET, built on generic math (INumber… |
| 2026-12-30 16:35:49 | [Aion.NodaTime](https://www.nuget.org/packages/Aion.NodaTime) | 0.1.0 | rweritz | Aion numeric time series with NodaTime instants, zoned aggregation and native s… |
| 2026-12-30 16:35:51 | [Aion.Formulas](https://www.nuget.org/packages/Aion.Formulas) | 0.1.0 | rweritz | Compile and stream time series formulas over named series, with missing value p… |
| 2026-12-30 16:36:18 | [NitroJIT](https://www.nuget.org/packages/NitroJIT) | 11.0.1.10057 | Curiosity GmbH | Compiles single methods (DynamicMethod, MethodBuilder, any MethodInfo) with Nit… |
| 2026-12-30 16:36:21 | [NitroJIT.Runtime](https://www.nuget.org/packages/NitroJIT.Runtime) | 11.0.1.10057 | Curiosity GmbH | Nitro, a very fast JIT for .NET 11: the native library (Linux x64; experimental… |
| 2026-12-30 16:40:10 | [TYoshimura.MultiPrecision.ChebyshevInterpolation](https://www.nuget.org/packages/TYoshimura.MultiPrecision.ChebyshevInterpolation) | 1.0.0 | T.Yoshimura | Multivariate Chebyshev interpolation and least-squares approximation with multi… |
| 2026-12-30 16:48:09 | [Ismcts](https://www.nuget.org/packages/Ismcts) | 0.1.0 | moleculemove | Information set Monte Carlo tree search for .NET: closed loop, open loop, singl… |
| 2026-12-30 16:56:18 | [Novolis.Avalonia.Render](https://www.nuget.org/packages/Novolis.Avalonia.Render) | 2027.0.1.327 | Novolis | Shared studio renderer: quality settings, Picture Viewer, and host contract for… |
| 2026-12-30 17:01:46 | [Helio.Android](https://www.nuget.org/packages/Helio.Android) | 1.0.0 | txrbo_raccoon | Android host for Helio: an activity that runs a Helio window on SDL2. |
| 2026-12-30 17:07:18 | [OpenNetPdf](https://www.nuget.org/packages/OpenNetPdf) | 0.1.0 | Ashley Marques | Bounded PDF reading, writing and document operations for .NET 10. Includes docu… |
| 2026-12-30 17:13:11 | [Gloaming.CommandReceipts.EntityFrameworkCore.SqlServer](https://www.nuget.org/packages/Gloaming.CommandReceipts.EntityFrameworkCore.SqlServer) | 0.4.0 | oxface | An EF Core mapping of the SQL Server command receipts table, for migrations onl… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
