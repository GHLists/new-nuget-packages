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

## Latest list — 2026-12-21 23:21 UTC

New packages created between 2026-12-21 22:19 UTC and 2026-12-21 23:21 UTC.

[Full CSV](data/new-nuget-packages-2026-12-21T23-21-32-383942Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-21 22:33:16 | [Shmuelie.MSBuild.Compression](https://www.nuget.org/packages/Shmuelie.MSBuild.Compression) | 1.0.0 | Shmueli Englard | MSBuild tasks for creating archives and extracting files from archives. |
| 2026-12-21 22:33:16 | [Shmuelie.MSBuild.Publish](https://www.nuget.org/packages/Shmuelie.MSBuild.Publish) | 1.0.0 | Shmueli Englard | MSBuild tasks for publishing NuGet packages. |
| 2026-12-21 22:33:16 | [Shmuelie.MSBuild.MsixPackaging](https://www.nuget.org/packages/Shmuelie.MSBuild.MsixPackaging) | 1.0.0 | Shmueli Englard | MSBuild SDK for packaging multiple .NET projects into a single sideloadable MSI… |
| 2026-12-21 22:35:01 | [Shmuelie.Dsc.SchemaGen](https://www.nuget.org/packages/Shmuelie.Dsc.SchemaGen) | 1.2.0 | Shmueli Englard | Roslyn incremental source generator emitting compile-time DSC v3 JSON Schema (d… |
| 2026-12-21 22:48:20 | [FloatFrame.Render](https://www.nuget.org/packages/FloatFrame.Render) | 0.2.2 | FloatFrame | Await CS2 skin renders with typed views, automatic polling, retries, and public… |
| 2026-12-21 22:53:27 | [Kawa.Aspire](https://www.nuget.org/packages/Kawa.Aspire) | 0.5.0 | Kawa contributors | Aspire service defaults for Kawa telemetry, health checks, and service discover… |
| 2026-12-21 22:53:28 | [Kawa.Aspire.Hosting](https://www.nuget.org/packages/Kawa.Aspire.Hosting) | 0.5.0 | Kawa contributors | Aspire AppHost resource extensions for Kawa services and CLI projects. |
| 2026-12-21 22:53:29 | [Kawa.Cli](https://www.nuget.org/packages/Kawa.Cli) | 0.5.0 | Kawa contributors | System.CommandLine adapter for Kawa use cases. |
| 2026-12-21 22:53:32 | [Kawa.Grpc](https://www.nuget.org/packages/Kawa.Grpc) | 0.5.0 | Kawa contributors | Standard protobuf gRPC adapter for Kawa use cases. |
| 2026-12-21 22:53:33 | [Kawa.Grpc.Generators](https://www.nuget.org/packages/Kawa.Grpc.Generators) | 0.5.0 | Kawa contributors | Build-time protobuf schema generation for Kawa use cases. |
| 2026-12-21 22:53:34 | [Kawa.Grpc.ProtoAdapter](https://www.nuget.org/packages/Kawa.Grpc.ProtoAdapter) | 0.5.0 | Kawa contributors | Explicit adapters between existing protobuf types and Kawa contracts. |
| 2026-12-21 22:53:35 | [Kawa.MagicOnion](https://www.nuget.org/packages/Kawa.MagicOnion) | 0.5.0 | Kawa contributors | MagicOnion gRPC adapter for Kawa use cases. |
| 2026-12-21 22:53:36 | [Kawa.MagicOnion.Generators](https://www.nuget.org/packages/Kawa.MagicOnion.Generators) | 0.5.0 | Kawa contributors | Package Description |
| 2026-12-21 22:53:37 | [Kawa.Templates](https://www.nuget.org/packages/Kawa.Templates) | 0.5.0 | Kawa contributors | CLI, MagicOnion, protobuf gRPC and Aspire project templates for Kawa. |
| 2026-12-21 22:53:38 | [Kawa.Tool](https://www.nuget.org/packages/Kawa.Tool) | 0.5.0 | Kawa contributors | Explicit protobuf schema export for Kawa applications. |
| 2026-12-21 22:55:37 | [WindowsAppClassifier.Online](https://www.nuget.org/packages/WindowsAppClassifier.Online) | 1.2.1 | WindowsAppClassifier | C#/.NET SDK for Windows running process classification, application and game de… |
| 2026-12-21 22:55:39 | [MdTest.Cli](https://www.nuget.org/packages/MdTest.Cli) | 1.0.1 | mdtest contributors | Test opt-in shell examples in Markdown locally and in GitHub Actions. |
| 2026-12-21 22:56:28 | [WindowsAppClassifier](https://www.nuget.org/packages/WindowsAppClassifier) | 1.2.1 | WindowsAppClassifier | Offline C#/.NET SDK for Windows running process classification, application and… |
| 2026-12-21 22:59:39 | [ZxcvbnRsCs](https://www.nuget.org/packages/ZxcvbnRsCs) | 0.1.0 | btbutts | High-performance, Native AOT-compatible .NET wrapper around the Rust zxcvbn pas… |
| 2026-12-21 23:01:34 | [GM.Platform.Client](https://www.nuget.org/packages/GM.Platform.Client) | 1.0.0 | Giorgi Metskhvarishvili | Typed, fail-safe client for the GM.Platform service: cached app-wide config (ve… |
| 2026-12-21 23:01:34 | [GM.Platform.Domain](https://www.nuget.org/packages/GM.Platform.Domain) | 1.0.0 | Giorgi Metskhvarishvili | GM.Platform domain model — app versions per platform, languages, platform setti… |
| 2026-12-21 23:01:35 | [GM.Platform.Persistence](https://www.nuget.org/packages/GM.Platform.Persistence) | 1.0.0 | Giorgi Metskhvarishvili | EF Core persistence for GM.Platform — entity type configurations mapping app ve… |
| 2026-12-21 23:01:36 | [GM.Platform](https://www.nuget.org/packages/GM.Platform) | 1.0.0 | Giorgi Metskhvarishvili | App-wide runtime configuration primitives for GM-based apps: semantic app-versi… |
| 2026-12-21 23:02:40 | [Shmuelie.Zio.Windows](https://www.nuget.org/packages/Shmuelie.Zio.Windows) | 1.0.0 | Shmueli Englard | Windows-specific implementations of IFileSystem for Zio. |
| 2026-12-21 23:13:19 | [Core.DeveloperIntelligencePlatform](https://www.nuget.org/packages/Core.DeveloperIntelligencePlatform) | 1.0.0.26356 | DeveloperIntelligencePlatform… | Package Description |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
