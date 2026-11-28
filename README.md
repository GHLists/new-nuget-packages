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

## Latest list — 2026-11-28 21:20 UTC

New packages created between 2026-11-28 20:19 UTC and 2026-11-28 21:20 UTC.

[Full CSV](data/new-nuget-packages-2026-11-28T21-20-04-469286Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-11-28 20:19:31 | [LargeFileUploader.Core](https://www.nuget.org/packages/LargeFileUploader.Core) | 3.5.0 | Shadab Shaikh | The cloud-neutral core of LargeFileUploader: the upload API, the ready-made dra… |
| 2026-11-28 20:19:32 | [LargeFileUploader.Storage.Azure](https://www.nuget.org/packages/LargeFileUploader.Storage.Azure) | 3.5.0 | Shadab Shaikh | Azure Blob Storage for LargeFileUploader: each chunk is staged as a block and t… |
| 2026-11-28 20:19:35 | [LargeFileUploader.Storage.AwsS3](https://www.nuget.org/packages/LargeFileUploader.Storage.AwsS3) | 3.5.0 | Shadab Shaikh | AWS S3 storage for LargeFileUploader: install it and set "FileUploader": { "Pro… |
| 2026-11-28 20:19:36 | [LargeFileUploader.Storage.Dropbox](https://www.nuget.org/packages/LargeFileUploader.Storage.Dropbox) | 3.5.0 | Shadab Shaikh | Dropbox storage for LargeFileUploader: install it and set "FileUploader": { "Pr… |
| 2026-11-28 20:22:30 | [VL.Video.VirtualCamera](https://www.nuget.org/packages/VL.Video.VirtualCamera) | 1.0.0 | bj-rn | Windows 11 virtual camera output for vvvv gamma: share any Stride texture or Sk… |
| 2026-11-28 20:34:24 | [Pervaxis.Genesis.Entitlements](https://www.nuget.org/packages/Pervaxis.Genesis.Entitlements) | 3.6.0 | Clarivex Technologies | Package Description |
| 2026-11-28 20:35:04 | [Dotnetstore.IntegrationFlow.Engine](https://www.nuget.org/packages/Dotnetstore.IntegrationFlow.Engine) | 0.1.0 | hasse29 | Environment orchestration for Dotnetstore.IntegrationFlow. |
| 2026-11-28 20:35:05 | [Dotnetstore.IntegrationFlow.Testing.Xunit](https://www.nuget.org/packages/Dotnetstore.IntegrationFlow.Testing.Xunit) | 0.1.0 | hasse29 | xUnit v3 fixtures for Dotnetstore.IntegrationFlow. |
| 2026-11-28 20:35:05 | [Dotnetstore.IntegrationFlow.Testing](https://www.nuget.org/packages/Dotnetstore.IntegrationFlow.Testing) | 0.1.0 | hasse29 | Event and eventual assertions for Dotnetstore.IntegrationFlow. |
| 2026-11-28 20:35:06 | [Dotnetstore.IntegrationFlow.RabbitMQ](https://www.nuget.org/packages/Dotnetstore.IntegrationFlow.RabbitMQ) | 0.1.0 | hasse29 | RabbitMQ provider for Dotnetstore.IntegrationFlow: container, publishing and me… |
| 2026-11-28 20:35:07 | [Dotnetstore.IntegrationFlow.Core](https://www.nuget.org/packages/Dotnetstore.IntegrationFlow.Core) | 0.1.0 | hasse29 | Public contracts for Dotnetstore.IntegrationFlow. |
| 2026-11-28 20:35:08 | [Dotnetstore.IntegrationFlow.PostgreSql](https://www.nuget.org/packages/Dotnetstore.IntegrationFlow.PostgreSql) | 0.1.0 | hasse29 | PostgreSQL provider for Dotnetstore.IntegrationFlow, based on Testcontainers an… |
| 2026-11-28 20:53:58 | [Synthapixel.MonoGame.AgentTools](https://www.nuget.org/packages/Synthapixel.MonoGame.AgentTools) | 0.2.0 | Synthapixel | Development-time tools that let coding agents run a MonoGame game deterministic… |
| 2026-11-28 20:53:58 | [Synthapixel.MonoGame.AgentTools.Mcp](https://www.nuget.org/packages/Synthapixel.MonoGame.AgentTools.Mcp) | 0.2.0 | Synthapixel | MCP server for Synthapixel.MonoGame.AgentTools: builds and captures a MonoGame… |
| 2026-11-28 21:08:12 | [SplashTheMusical.DependencyModule](https://www.nuget.org/packages/SplashTheMusical.DependencyModule) | 0.0.1-alpha | Ian Johnson | Registers SplashTheMusical's services in Microsoft.Extensions.DependencyInjecti… |
| 2026-11-28 21:08:12 | [SplashTheMusical.Layout](https://www.nuget.org/packages/SplashTheMusical.Layout) | 0.0.1-alpha | Ian Johnson | Graph layout engines, with no knowledge of Mermaid. |
| 2026-11-28 21:08:13 | [SplashTheMusical](https://www.nuget.org/packages/SplashTheMusical) | 0.0.1-alpha | Ian Johnson | Parse, generate and render Mermaid diagrams in .NET. |
| 2026-11-28 21:08:53 | [OneGTMLab.NetRevenueRetention](https://www.nuget.org/packages/OneGTMLab.NetRevenueRetention) | 1.0.0 | OneGTMLab | Net revenue retention and gross revenue retention from a CSV of customer MRR at… |
| 2026-11-28 21:08:55 | [OneGTMLab.CacByChannel](https://www.nuget.org/packages/OneGTMLab.CacByChannel) | 1.0.0 | OneGTMLab | Customer acquisition cost by channel from a CSV of spend and new customers per… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
