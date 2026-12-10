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

## Latest list — 2026-12-10 10:20 UTC

New packages created between 2026-12-10 09:19 UTC and 2026-12-10 10:20 UTC.

[Full CSV](data/new-nuget-packages-2026-12-10T10-20-20-785778Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-10 09:20:13 | [EasyBuild.ShipIt.any](https://www.nuget.org/packages/EasyBuild.ShipIt.any) | 4.0.0 | Maxime Mangel | Package Description |
| 2026-12-10 09:20:14 | [EasyBuild.ShipIt.win-arm64](https://www.nuget.org/packages/EasyBuild.ShipIt.win-arm64) | 4.0.0 | Maxime Mangel | Package Description |
| 2026-12-10 09:20:20 | [EasyBuild.ShipIt.linux-arm64](https://www.nuget.org/packages/EasyBuild.ShipIt.linux-arm64) | 4.0.0 | Maxime Mangel | Package Description |
| 2026-12-10 09:20:23 | [EasyBuild.ShipIt.win-x64](https://www.nuget.org/packages/EasyBuild.ShipIt.win-x64) | 4.0.0 | Maxime Mangel | Package Description |
| 2026-12-10 09:20:24 | [EasyBuild.ShipIt.osx-arm64](https://www.nuget.org/packages/EasyBuild.ShipIt.osx-arm64) | 4.0.0 | Maxime Mangel | Package Description |
| 2026-12-10 09:20:25 | [EasyBuild.ShipIt.linux-x64](https://www.nuget.org/packages/EasyBuild.ShipIt.linux-x64) | 4.0.0 | Maxime Mangel | Package Description |
| 2026-12-10 09:20:26 | [EasyBuild.ShipIt.osx-x64](https://www.nuget.org/packages/EasyBuild.ShipIt.osx-x64) | 4.0.0 | Maxime Mangel | Package Description |
| 2026-12-10 09:21:02 | [Yggdrasil.Crypto](https://www.nuget.org/packages/Yggdrasil.Crypto) | 0.3.0-alpha | KotBehamot | Cryptographic primitives for MLS and PQ messaging: DHKEM(P-256), ML-KEM-768, hy… |
| 2026-12-10 09:21:03 | [Yggdrasil.Abstractions](https://www.nuget.org/packages/Yggdrasil.Abstractions) | 0.3.0-alpha | KotBehamot | Shared interfaces for group encryption (MLS RFC 9420, Sender Keys) — IGroupCryp… |
| 2026-12-10 09:21:04 | [Yggdrasil.Abstractions.Testing](https://www.nuget.org/packages/Yggdrasil.Abstractions.Testing) | 0.3.0-alpha | KotBehamot | NUnit contract tests for IGroupCryptoSession implementations (MLS, Sender Keys) |
| 2026-12-10 09:21:04 | [Yggdrasil.Mls](https://www.nuget.org/packages/Yggdrasil.Mls) | 0.3.0-alpha | KotBehamot | MLS (RFC 9420) group encryption library for .NET — TreeKEM, epoch-based forward… |
| 2026-12-10 09:46:10 | [Odin.AspNetCore.Antiforgery.Client](https://www.nuget.org/packages/Odin.AspNetCore.Antiforgery.Client) | 0.9.148 | Mark Derman | Provides a redirect-safe HTTP client for obtaining and sending ASP.NET Core ant… |
| 2026-12-10 09:46:10 | [Odin.AspNetCore.Antiforgery.Server](https://www.nuget.org/packages/Odin.AspNetCore.Antiforgery.Server) | 0.9.148 | Mark Derman | Issues and validates ASP.NET Core antiforgery tokens for selected application e… |
| 2026-12-10 09:59:57 | [TF.Coroutine](https://www.nuget.org/packages/TF.Coroutine) | 1.0.0 | TianFan | Coroutine library for C# |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
