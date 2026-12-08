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

## Latest list — 2026-12-08 11:19 UTC

New packages created between 2026-12-08 10:18 UTC and 2026-12-08 11:19 UTC.

[Full CSV](data/new-nuget-packages-2026-12-08T11-19-28-512199Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-08 10:27:33 | [CleanOpcUA.Tool](https://www.nuget.org/packages/CleanOpcUA.Tool) | 3.0.0-alpha14 | Uwe Thomas | Command-line tools for CleanOpcUA. |
| 2026-12-08 10:27:38 | [Whatever.Gherkin.Analyzers](https://www.nuget.org/packages/Whatever.Gherkin.Analyzers) | 1.0.10 | Whatever.Gherkin.Analyzers | Roslyn analyzers and code fixes for Gherkin feature files. projectPrefix and se… |
| 2026-12-08 10:28:35 | [RestFetch.OpenApi](https://www.nuget.org/packages/RestFetch.OpenApi) | 0.3.0 | al0rid4l | RestFetch OpenAPI Library |
| 2026-12-08 10:32:49 | [RestFetch.OpenApi.Cli.win-x64](https://www.nuget.org/packages/RestFetch.OpenApi.Cli.win-x64) | 0.3.0 | al0rid4l | RestFetch OpenAPI CLI |
| 2026-12-08 10:32:51 | [RestFetch.OpenApi.Cli.osx-arm64](https://www.nuget.org/packages/RestFetch.OpenApi.Cli.osx-arm64) | 0.3.0 | al0rid4l | RestFetch OpenAPI CLI |
| 2026-12-08 10:32:53 | [RestFetch.OpenApi.Cli.linux-x64](https://www.nuget.org/packages/RestFetch.OpenApi.Cli.linux-x64) | 0.3.0 | al0rid4l | RestFetch OpenAPI CLI |
| 2026-12-08 10:32:55 | [RestFetch.OpenApi.Cli.linux-arm64](https://www.nuget.org/packages/RestFetch.OpenApi.Cli.linux-arm64) | 0.3.0 | al0rid4l | RestFetch OpenAPI CLI |
| 2026-12-08 10:32:56 | [RestFetch.OpenApi.Cli.any](https://www.nuget.org/packages/RestFetch.OpenApi.Cli.any) | 0.3.0 | al0rid4l | RestFetch OpenAPI CLI |
| 2026-12-08 10:32:57 | [RestFetch.OpenApi.Cli](https://www.nuget.org/packages/RestFetch.OpenApi.Cli) | 0.3.0 | al0rid4l | RestFetch OpenAPI CLI |
| 2026-12-08 10:33:29 | [NettyApps.Platform.Encryption](https://www.nuget.org/packages/NettyApps.Platform.Encryption) | 1.0.0 | NettyApps | AES-256-GCM (AEAD) tabanlı uygulama içi ve IConfiguration (appsettings.json) şi… |
| 2026-12-08 10:33:57 | [RestFetch.Transport.Impersonate](https://www.nuget.org/packages/RestFetch.Transport.Impersonate) | 0.3.0 | al0rid4l | Browser TLS (JA3/JA4 + BoringSSL) and HTTP/2 fingerprint-emulating transport fo… |
| 2026-12-08 10:36:35 | [RestFetch.Transport.Hyper](https://www.nuget.org/packages/RestFetch.Transport.Hyper) | 0.3.0 | al0rid4l | High-performance native Rust hyper 1.x HTTP/1.1, HTTP/2, and rustls transport f… |
| 2026-12-08 10:44:10 | [LibraryRentalService.MERVANS](https://www.nuget.org/packages/LibraryRentalService.MERVANS) | 1.0.0 | MERVANS | Библиотека расчета стоимости проката книг с учетом льгот читателей |
| 2026-12-08 10:45:02 | [MyFirstPackage_1093](https://www.nuget.org/packages/MyFirstPackage_1093) | 1.0.0 | zhensash | Package Description |
| 2026-12-08 10:50:21 | [Charta.PDFFiller](https://www.nuget.org/packages/Charta.PDFFiller) | 1.0.0 | Utku Celebi | Fill existing PDF forms (AcroForm) with Charta: set text, check boxes, radio gr… |
| 2026-12-08 10:51:50 | [NetJs.Microsoft.Extensions.Validation](https://www.nuget.org/packages/NetJs.Microsoft.Extensions.Validation) | 1.0.13 | Samson A. | Common validation abstractions and validation infrastructure for .NET applicati… |
| 2026-12-08 10:59:36 | [VL.ProjectionMapping](https://www.nuget.org/packages/VL.ProjectionMapping) | 1.0.1 | Simon Weckert | Projection Mapping and Immersive Setups in vvvv Mapping, edge blending and netw… |
| 2026-12-08 11:01:47 | [Starcloud.Kernel](https://www.nuget.org/packages/Starcloud.Kernel) | 0.1.0 | 星云创新 (Nebula Innovation) | Starcloud 最小插件内核：插件描述、依赖解析、服务注册、贡献点、事件总线。无平台依赖。 |
| 2026-12-08 11:02:02 | [ClientCraft.VisualBuilder.Umbraco](https://www.nuget.org/packages/ClientCraft.VisualBuilder.Umbraco) | 1.0.0 | Client Craft | Edit Umbraco pages the way they look. Click, type, drag and restyle the Block G… |
| 2026-12-08 11:03:30 | [Umbraco.Cli](https://www.nuget.org/packages/Umbraco.Cli) | 0.2.0-beta | Umbraco | Command-line tool for Umbraco products and services in development and CI pipel… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
