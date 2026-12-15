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

## Latest list — 2026-12-15 23:21 UTC

New packages created between 2026-12-15 22:21 UTC and 2026-12-15 23:21 UTC.

[Full CSV](data/new-nuget-packages-2026-12-15T23-21-59-641371Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-15 22:25:58 | [UnitTestEx.Azure.Functions.Durable](https://www.nuget.org/packages/UnitTestEx.Azure.Functions.Durable) | 7.1.0-preview | Avanade | Preview Functions entry points and attribute-based discovery over the host-neut… |
| 2026-12-15 22:29:12 | [Inception](https://www.nuget.org/packages/Inception) | 1.0.0 | Joel Christner | Inception is a simple library to run C# source files from your application, com… |
| 2026-12-15 22:34:14 | [BMD.NovaCore.AspNetCore](https://www.nuget.org/packages/BMD.NovaCore.AspNetCore) | 0.2.0 | Muhammed Ali AK | NovaCore web building blocks: modular host defaults, ProblemDetails, Result to… |
| 2026-12-15 22:34:14 | [BMD.NovaCore.Scalar](https://www.nuget.org/packages/BMD.NovaCore.Scalar) | 0.2.0 | Muhammed Ali AK | NovaCore add-on: the Scalar API reference UI for the OpenAPI document, mapped i… |
| 2026-12-15 22:34:15 | [BMD.NovaCore.OpenTelemetry](https://www.nuget.org/packages/BMD.NovaCore.OpenTelemetry) | 0.2.0 | Muhammed Ali AK | NovaCore add-on: OpenTelemetry logs, metrics and tracing for ASP.NET Core, Http… |
| 2026-12-15 22:34:16 | [BMD.NovaCore.EntityFrameworkCore](https://www.nuget.org/packages/BMD.NovaCore.EntityFrameworkCore) | 0.2.0 | Muhammed Ali AK | NovaCore persistence building blocks: module-owned EF Core DbContexts, audit st… |
| 2026-12-15 22:34:16 | [BMD.NovaCore.Abstractions](https://www.nuget.org/packages/BMD.NovaCore.Abstractions) | 0.2.0 | Muhammed Ali AK | NovaCore building blocks: Result, paging, base entities and messaging abstracti… |
| 2026-12-15 22:34:17 | [BMD.NovaCore.MultiTenancy](https://www.nuget.org/packages/BMD.NovaCore.MultiTenancy) | 0.2.0 | Muhammed Ali AK | NovaCore add-on: tenants, memberships, the tenant life cycle and the per-reques… |
| 2026-12-15 22:34:18 | [BMD.NovaCore.Identity.OpenIddict](https://www.nuget.org/packages/BMD.NovaCore.Identity.OpenIddict) | 0.2.0 | Muhammed Ali AK | NovaCore add-on: an OpenID Connect provider built on ASP.NET Core Identity and… |
| 2026-12-15 22:34:18 | [BMD.NovaCore.Serilog](https://www.nuget.org/packages/BMD.NovaCore.Serilog) | 0.2.0 | Muhammed Ali AK | NovaCore add-on: Serilog structured logging for the host (console, plus Seq whe… |
| 2026-12-15 22:46:32 | [LoroSharp](https://www.nuget.org/packages/LoroSharp) | 1.21.1 | lorosharp contributors | UniFFI C# bindings for Loro, a high-performance CRDT library for local-first ap… |
| 2026-12-15 23:02:50 | [Elekto.XsltApply](https://www.nuget.org/packages/Elekto.XsltApply) | 1.0.0 | Elekto Produtos Financeiros | Applies XSLT transforms to XML configuration files in place, by naming conventi… |
| 2026-12-15 23:05:28 | [CipherBird](https://www.nuget.org/packages/CipherBird) | 2.0.0 | Crdzbird | CipherBird for .NET: SHA-2, BLAKE2b, BLAKE3, HMAC, HKDF, Argon2id, XChaCha20-Po… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
