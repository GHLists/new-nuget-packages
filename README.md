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

## Latest list — 2026-12-31 22:20 UTC

New packages created between 2026-12-31 21:21 UTC and 2026-12-31 22:20 UTC.

[Full CSV](data/new-nuget-packages-2026-12-31T22-20-43-785129Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-31 21:22:48 | [jtq](https://www.nuget.org/packages/jtq) | 0.1.2 | Nathan Coleman | A jq-style command line tool that queries and transforms JSON with JSONata. |
| 2026-12-31 21:31:13 | [Com.Mauimazing.Wallet](https://www.nuget.org/packages/Com.Mauimazing.Wallet) | 0.1.0 | mauimazing | Apple Wallet and Google Wallet passes for .NET MAUI: add signed .pkpass files t… |
| 2026-12-31 21:35:18 | [Lettuce.Log.ContextLogger](https://www.nuget.org/packages/Lettuce.Log.ContextLogger) | 1.0.0 | Lettuce Studios | A wrapped logger that allows for context information when logging |
| 2026-12-31 21:38:22 | [DevKitTest](https://www.nuget.org/packages/DevKitTest) | 1.0.0 | Abimael | DevKit library for .NET |
| 2026-12-31 21:38:22 | [Tedd.Commodore.DevTools](https://www.nuget.org/packages/Tedd.Commodore.DevTools) | 0.1.86 | Tedd Hansen | Debugger and AI tooling for the Tedd.Commodore cycle-exact Commodore 64 / 128 e… |
| 2026-12-31 21:38:26 | [Tedd.Commodore.DevTools.Cli](https://www.nuget.org/packages/Tedd.Commodore.DevTools.Cli) | 0.1.86 | Tedd Hansen | c64dev: a headless, cycle-exact Commodore 64 / 128 with a debugger for AI agent… |
| 2026-12-31 21:47:20 | [DarkPeak.Functional.DependencyInjection](https://www.nuget.org/packages/DarkPeak.Functional.DependencyInjection) | 2.0.0 | Andrew Jones | Dependency injection and configuration support for DarkPeak.Functional named re… |
| 2026-12-31 21:47:21 | [DarkPeak.Functional.Logging](https://www.nuget.org/packages/DarkPeak.Functional.Logging) | 2.0.0 | Andrew Jones | Microsoft.Extensions.Logging integration for DarkPeak.Functional. Log failed Re… |
| 2026-12-31 21:47:22 | [DarkPeak.Functional.Messaging](https://www.nuget.org/packages/DarkPeak.Functional.Messaging) | 2.0.0 | Andrew Jones | Messaging runtime for DarkPeak.Functional: hosted consumers that turn a handler… |
| 2026-12-31 21:47:23 | [DarkPeak.Functional.Messaging.Abstractions](https://www.nuget.org/packages/DarkPeak.Functional.Messaging.Abstractions) | 2.0.0 | Andrew Jones | Abstractions for DarkPeak.Functional.Messaging: Result-returning handler and pu… |
| 2026-12-31 21:47:23 | [DarkPeak.Functional.Messaging.AmazonSqs](https://www.nuget.org/packages/DarkPeak.Functional.Messaging.AmazonSqs) | 2.0.0 | Andrew Jones | Amazon SQS transport for DarkPeak.Functional.Messaging: long-polling consumers,… |
| 2026-12-31 21:47:24 | [DarkPeak.Functional.Messaging.AspNet](https://www.nuget.org/packages/DarkPeak.Functional.Messaging.AspNet) | 2.0.0 | Andrew Jones | Protected ASP.NET Core operations endpoints for DarkPeak.Functional.Messaging:… |
| 2026-12-31 21:47:25 | [DarkPeak.Functional.Messaging.AzureServiceBus](https://www.nuget.org/packages/DarkPeak.Functional.Messaging.AzureServiceBus) | 2.0.0 | Andrew Jones | Azure Service Bus transport for DarkPeak.Functional.Messaging: a receive pump w… |
| 2026-12-31 21:47:25 | [DarkPeak.Functional.Messaging.Dapper](https://www.nuget.org/packages/DarkPeak.Functional.Messaging.Dapper) | 2.0.0 | Andrew Jones | Dapper outbox and inbox store for DarkPeak.Functional.Messaging: stage messages… |
| 2026-12-31 21:47:26 | [DarkPeak.Functional.Messaging.EntityFramework](https://www.nuget.org/packages/DarkPeak.Functional.Messaging.EntityFramework) | 2.0.0 | Andrew Jones | Entity Framework Core outbox and inbox store for DarkPeak.Functional.Messaging:… |
| 2026-12-31 21:47:27 | [DarkPeak.Functional.Messaging.HealthChecks](https://www.nuget.org/packages/DarkPeak.Functional.Messaging.HealthChecks) | 2.0.0 | Andrew Jones | Health checks for DarkPeak.Functional.Messaging consumers: an aggregate check a… |
| 2026-12-31 21:47:27 | [DarkPeak.Functional.Messaging.Kafka](https://www.nuget.org/packages/DarkPeak.Functional.Messaging.Kafka) | 2.0.0 | Andrew Jones | Apache Kafka transport for DarkPeak.Functional.Messaging: consumer groups with… |
| 2026-12-31 21:47:29 | [DarkPeak.Functional.Messaging.RabbitMQ](https://www.nuget.org/packages/DarkPeak.Functional.Messaging.RabbitMQ) | 2.0.0 | Andrew Jones | RabbitMQ transport for DarkPeak.Functional.Messaging: consumers, publishing wit… |
| 2026-12-31 21:47:29 | [DarkPeak.Functional.OpenTelemetry](https://www.nuget.org/packages/DarkPeak.Functional.OpenTelemetry) | 2.0.0 | Andrew Jones | OpenTelemetry setup helpers for DarkPeak.Functional. Subscribe to the metrics a… |
| 2026-12-31 21:47:30 | [DarkPeak.Functional.Storage](https://www.nuget.org/packages/DarkPeak.Functional.Storage) | 2.0.0 | Andrew Jones | A small key-based object store for DarkPeak.Functional: write, read, find, dele… |
| 2026-12-31 21:47:31 | [DarkPeak.Functional.Storage.AzureBlobs](https://www.nuget.org/packages/DarkPeak.Functional.Storage.AzureBlobs) | 2.0.0 | Andrew Jones | Azure Blob Storage object store for DarkPeak.Functional.Storage: streaming writ… |
| 2026-12-31 21:47:32 | [DarkPeak.Functional.Storage.S3](https://www.nuget.org/packages/DarkPeak.Functional.Storage.S3) | 2.0.0 | Andrew Jones | Amazon S3 object store for DarkPeak.Functional.Storage. Implements IObjectStore… |
| 2026-12-31 22:01:44 | [DrawnUi.Android](https://www.nuget.org/packages/DrawnUi.Android) | 1.11.0.15 | Nick Kovalsky aka AppoMobi an… | Android host for DrawnUI: Vulkan or OpenGL canvas for .NET Android apps, side b… |
| 2026-12-31 22:01:47 | [DrawnUi.Android.Game](https://www.nuget.org/packages/DrawnUi.Android.Game) | 1.11.0.15 | Nick Kovalsky aka AppoMobi an… | Base class for implementing a game with SkiaSharp in an Android app without MAUI |
| 2026-12-31 22:02:01 | [DrawnUi.Blazor.Xaml](https://www.nuget.org/packages/DrawnUi.Blazor.Xaml) | 1.11.0.15 | Nick Kovalsky aka AppoMobi an… | Compiles .NET MAUI XAML with DrawnUI controls to C# while a Blazor WebAssembly… |
| 2026-12-31 22:02:04 | [DrawnUi.iOS](https://www.nuget.org/packages/DrawnUi.iOS) | 1.11.0.15 | Nick Kovalsky aka AppoMobi an… | iOS host for DrawnUI: Metal canvas for .NET iOS apps, side by side with UIKit v… |
| 2026-12-31 22:02:07 | [DrawnUi.iOS.Game](https://www.nuget.org/packages/DrawnUi.iOS.Game) | 1.11.0.15 | Nick Kovalsky aka AppoMobi an… | Base class for implementing a game with SkiaSharp in an iOS app without MAUI |
| 2026-12-31 22:02:10 | [DrawnUi.MacCatalyst](https://www.nuget.org/packages/DrawnUi.MacCatalyst) | 1.11.0.15 | Nick Kovalsky aka AppoMobi an… | Mac host for DrawnUI: Metal canvas for .NET Mac Catalyst apps with mouse, track… |
| 2026-12-31 22:02:13 | [DrawnUi.MacCatalyst.Game](https://www.nuget.org/packages/DrawnUi.MacCatalyst.Game) | 1.11.0.15 | Nick Kovalsky aka AppoMobi an… | Base class for implementing a game with SkiaSharp in a Mac app without MAUI |
| 2026-12-31 22:02:16 | [DrawnUi.MacOS](https://www.nuget.org/packages/DrawnUi.MacOS) | 1.11.0.15 | Nick Kovalsky aka AppoMobi an… | Native macOS (AppKit) host for DrawnUI: a Metal canvas as a normal NSView, with… |
| 2026-12-31 22:02:19 | [DrawnUi.MacOS.Game](https://www.nuget.org/packages/DrawnUi.MacOS.Game) | 1.11.0.15 | Nick Kovalsky aka AppoMobi an… | Base class for implementing a game with SkiaSharp in a native macOS app |
| 2026-12-31 22:02:33 | [DrawnUi.Maui.MapsUi](https://www.nuget.org/packages/DrawnUi.Maui.MapsUi) | 1.11.0.15 | Nick Kovalsky aka AppoMobi an… | SkiaMapsUi DrawnUi control for .NET MAUI |
| 2026-12-31 22:03:01 | [DrawnUi.WinUI](https://www.nuget.org/packages/DrawnUi.WinUI) | 1.11.0.15 | Nick Kovalsky aka AppoMobi an… | WinUI 3 host for DrawnUI: GPU canvas for Windows App SDK apps, side by side wit… |
| 2026-12-31 22:03:03 | [DrawnUi.WinUI.Game](https://www.nuget.org/packages/DrawnUi.WinUI.Game) | 1.11.0.15 | Nick Kovalsky aka AppoMobi an… | Base class for implementing a game with SkiaSharp inside a WinUI 3 window |
| 2026-12-31 22:03:06 | [DrawnUi.WinUI.Xaml](https://www.nuget.org/packages/DrawnUi.WinUI.Xaml) | 1.11.0.15 | Nick Kovalsky aka AppoMobi an… | Compiles .NET MAUI XAML with DrawnUI controls to C# while a WinUI 3 app builds:… |
| 2026-12-31 22:03:14 | [DrawnUi.Wpf.Xaml](https://www.nuget.org/packages/DrawnUi.Wpf.Xaml) | 1.11.0.15 | Nick Kovalsky aka AppoMobi an… | Compiles .NET MAUI XAML with DrawnUI controls to C# while a WPF app builds: sam… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
