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

## Latest list — 2026-12-21 12:22 UTC

New packages created between 2026-12-21 11:23 UTC and 2026-12-21 12:22 UTC.

[Full CSV](data/new-nuget-packages-2026-12-21T12-22-11-50072Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-21 11:32:25 | [Varshith.MathLibrary](https://www.nuget.org/packages/Varshith.MathLibrary) | 1.0.0 | Varshith Reddy | A simple C# mathematical library for addition, subtraction, multiplication and… |
| 2026-12-21 11:34:51 | [TedToolkit.Annotations.Lifetime](https://www.nuget.org/packages/TedToolkit.Annotations.Lifetime) | 2026.12.21 | TedToolkit | Rust-inspired affine ownership, borrowing, and release lifetime annotations for… |
| 2026-12-21 11:37:19 | [McpIt.Tool](https://www.nuget.org/packages/McpIt.Tool) | 2.2.0 | Tornike Matiashvili | Diagnose McpIt project setup, source generator registration and live MCP tool d… |
| 2026-12-21 11:48:43 | [Beskar.Secrets](https://www.nuget.org/packages/Beskar.Secrets) | 11.0.0 | Marvin Drude | Zero-allocation, NativeAOT-ready secret management, HKDF-hardened AEAD envelope… |
| 2026-12-21 11:48:44 | [Beskar.Secrets.Synced](https://www.nuget.org/packages/Beskar.Secrets.Synced) | 11.0.0 | Marvin Drude | Stateless database-synced cluster vault and key ring for Beskar.Secrets with AE… |
| 2026-12-21 11:48:44 | [Beskar.Secrets.Audit](https://www.nuget.org/packages/Beskar.Secrets.Audit) | 11.0.0 | Marvin Drude | Automatic Beskar.Audit integration adapter for Beskar.Secrets recording secret… |
| 2026-12-21 11:48:45 | [Beskar.Secrets.Contracts](https://www.nuget.org/packages/Beskar.Secrets.Contracts) | 11.0.0 | Marvin Drude | Zero-reflection contracts, memory-safe secret leases, enums, attributes, models… |
| 2026-12-21 11:48:46 | [Beskar.Secrets.AspNetCore](https://www.nuget.org/packages/Beskar.Secrets.AspNetCore) | 11.0.0 | Marvin Drude | ASP.NET Core dependency injection, hosted lifecycle, health checks, and live-re… |
| 2026-12-21 11:48:47 | [Beskar.Secrets.Mqtt](https://www.nuget.org/packages/Beskar.Secrets.Mqtt) | 11.0.0 | Marvin Drude | Beskar.Mqtt v5.0 push invalidation and reconnect watermark catch-up adapter for… |
| 2026-12-21 11:48:48 | [Beskar.Secrets.KeyProviders](https://www.nuget.org/packages/Beskar.Secrets.KeyProviders) | 11.0.0 | Marvin Drude | Auto-unseal root-of-trust key wrapping providers for Beskar.Secrets including W… |
| 2026-12-21 11:49:33 | [Azunt.Editor](https://www.nuget.org/packages/Azunt.Editor) | 0.8.17 | Azunt | Lightweight editor for ASP.NET Core MVC, Razor Pages, and Blazor Server. |
| 2026-12-21 11:49:58 | [Azunt.Editor.Export](https://www.nuget.org/packages/Azunt.Editor.Export) | 0.8.17 | Azunt | Optional PDF, DOCX and XLSX document exports for ASP.NET Core applications. |
| 2026-12-21 11:53:25 | [Genbox.Sdk.Test](https://www.nuget.org/packages/Genbox.Sdk.Test) | 0.1.0 | Ian Qvist | xUnit and Microsoft Testing Platform conventions for Genbox projects. |
| 2026-12-21 11:53:25 | [Genbox.Sdk.SourceGenerator](https://www.nuget.org/packages/Genbox.Sdk.SourceGenerator) | 0.1.0 | Ian Qvist | Build and package C# Roslyn source generators for Genbox projects. |
| 2026-12-21 11:53:25 | [Genbox.Sdk.Build](https://www.nuget.org/packages/Genbox.Sdk.Build) | 0.1.0 | Ian Qvist | The MSBuild SDK of a repository's Build.cs. It references the Genbox.Sdk.Builde… |
| 2026-12-21 11:53:25 | [Genbox.Sdk.Example](https://www.nuget.org/packages/Genbox.Sdk.Example) | 0.1.0 | Ian Qvist | Example project conventions for Genbox projects. |
| 2026-12-21 11:53:26 | [Genbox.Sdk.Console](https://www.nuget.org/packages/Genbox.Sdk.Console) | 0.1.0 | Ian Qvist | Console executable and .NET tool conventions for Genbox projects. |
| 2026-12-21 11:53:26 | [Genbox.Sdk.Library](https://www.nuget.org/packages/Genbox.Sdk.Library) | 0.1.0 | Ian Qvist | Library build, dependency, and NuGet packaging conventions for Genbox projects. |
| 2026-12-21 11:53:26 | [Genbox.Sdk.Benchmark](https://www.nuget.org/packages/Genbox.Sdk.Benchmark) | 0.1.0 | Ian Qvist | BenchmarkDotNet build conventions for Genbox projects. |
| 2026-12-21 11:53:27 | [Genbox.Sdk.Web](https://www.nuget.org/packages/Genbox.Sdk.Web) | 0.1.0 | Ian Qvist | ASP.NET Core build and analyzer conventions for Genbox projects. |
| 2026-12-21 11:53:27 | [Genbox.Sdk.Builder](https://www.nuget.org/packages/Genbox.Sdk.Builder) | 0.1.0 | Ian Qvist | Builds, tests, packs, benchmarks, and updates repositories that use Genbox.Sdk.… |
| 2026-12-21 11:53:28 | [Genbox.Sdk.Templates](https://www.nuget.org/packages/Genbox.Sdk.Templates) | 0.1.0 | Ian Qvist | Starter repositories for Genbox.Sdk libraries, C# source generators, console ap… |
| 2026-12-21 12:11:01 | [Roxy.Entities](https://www.nuget.org/packages/Roxy.Entities) | 1.0.0 | Bruno Sales | Data-oriented ECS runtime for .NET 10, NativeAOT- and WebAssembly-compatible, w… |
| 2026-12-21 12:14:13 | [Cueline](https://www.nuget.org/packages/Cueline) | 2.0.0 | Cueline contributors | The core of Cueline: stories, steps, narration cues and the camera, shared by t… |
| 2026-12-21 12:14:15 | [Cueline.Desktop](https://www.nuget.org/packages/Cueline.Desktop) | 2.0.0 | Cueline contributors | Records tests of Windows desktop applications, driven through UI Automation, as… |
| 2026-12-21 12:14:16 | [Cueline.Desktop.MSTest](https://www.nuget.org/packages/Cueline.Desktop.MSTest) | 2.0.0 | Cueline contributors | MSTest base class that runs a Cueline story as a test with Cueline.Desktop. |
| 2026-12-21 12:14:17 | [Cueline.Desktop.NUnit](https://www.nuget.org/packages/Cueline.Desktop.NUnit) | 2.0.0 | Cueline contributors | NUnit base class that runs a Cueline story as a test with Cueline.Desktop. |
| 2026-12-21 12:14:18 | [Cueline.Desktop.XUnit](https://www.nuget.org/packages/Cueline.Desktop.XUnit) | 2.0.0 | Cueline contributors | xUnit base class that runs a Cueline story as a test with Cueline.Desktop. |
| 2026-12-21 12:14:19 | [Cueline.Playwright](https://www.nuget.org/packages/Cueline.Playwright) | 2.0.0 | Cueline contributors | Records Playwright for .NET tests as narrated tutorial videos with Cueline. |
| 2026-12-21 12:14:20 | [Cueline.Playwright.MSTest](https://www.nuget.org/packages/Cueline.Playwright.MSTest) | 2.0.0 | Cueline contributors | MSTest base class that runs a Cueline story as a test with Cueline.Playwright. |
| 2026-12-21 12:14:21 | [Cueline.Playwright.NUnit](https://www.nuget.org/packages/Cueline.Playwright.NUnit) | 2.0.0 | Cueline contributors | NUnit base class that runs a Cueline story as a test with Cueline.Playwright. |
| 2026-12-21 12:14:22 | [Cueline.Playwright.XUnit](https://www.nuget.org/packages/Cueline.Playwright.XUnit) | 2.0.0 | Cueline contributors | xUnit base class that runs a Cueline story as a test with Cueline.Playwright. |
| 2026-12-21 12:14:23 | [Cueline.Selenium](https://www.nuget.org/packages/Cueline.Selenium) | 2.0.0 | Cueline contributors | Records Selenium WebDriver tests in Chromium as narrated tutorial videos with C… |
| 2026-12-21 12:14:24 | [Cueline.Selenium.MSTest](https://www.nuget.org/packages/Cueline.Selenium.MSTest) | 2.0.0 | Cueline contributors | MSTest base class that runs a Cueline story as a test with Cueline.Selenium. |
| 2026-12-21 12:14:25 | [Cueline.Selenium.NUnit](https://www.nuget.org/packages/Cueline.Selenium.NUnit) | 2.0.0 | Cueline contributors | NUnit base class that runs a Cueline story as a test with Cueline.Selenium. |
| 2026-12-21 12:14:26 | [Cueline.Selenium.XUnit](https://www.nuget.org/packages/Cueline.Selenium.XUnit) | 2.0.0 | Cueline contributors | xUnit base class that runs a Cueline story as a test with Cueline.Selenium. |
| 2026-12-21 12:15:00 | [HamzaBarrak.Xrm.Workflow.Core](https://www.nuget.org/packages/HamzaBarrak.Xrm.Workflow.Core) | 1.2026.12.21 | Hamza BARRAK | Reads the XAML of classic Dataverse (Dynamics 365) workflows into a neutral, ty… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
