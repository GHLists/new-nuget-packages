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

## Latest list — 2026-12-31 08:18 UTC

New packages created between 2026-12-31 07:21 UTC and 2026-12-31 08:18 UTC.

[Full CSV](data/new-nuget-packages-2026-12-31T08-18-47-538995Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-31 07:25:39 | [SimdDrawing](https://www.nuget.org/packages/SimdDrawing) | 1.0.0 | ShenYonghua | SimdDrawing 是 .NET 的纯托管中文文字与二维矢量图形绘制库，支持 Native AOT，全程不使用 Skia、ImageSharp、FreeT… |
| 2026-12-31 07:27:55 | [DelayQ](https://www.nuget.org/packages/DelayQ) | 1.0.0 | DelayQ Contributors | Redis-backed delay queues for .NET with scheduled delivery, cancellation, retri… |
| 2026-12-31 07:29:41 | [IToolX.Bridge.Contracts](https://www.nuget.org/packages/IToolX.Bridge.Contracts) | 0.2.4 | iToolX | Versioned native bridge capability contracts shared by iToolX hosts and shells. |
| 2026-12-31 07:29:45 | [IToolX.Command](https://www.nuget.org/packages/IToolX.Command) | 0.2.4 | iToolX | Versioned iToolX command catalog, invocation contracts, parser, validation, and… |
| 2026-12-31 07:29:50 | [IToolX.CommandGateway](https://www.nuget.org/packages/IToolX.CommandGateway) | 0.2.4 | iToolX | Embeddable authenticated iToolX command gateway pipeline with context leases, v… |
| 2026-12-31 07:29:53 | [IToolX.CommandGateway.Orleans](https://www.nuget.org/packages/IToolX.CommandGateway.Orleans) | 0.2.4 | iToolX | Durable Orleans replay, trusted approval, and audit adapters for the iToolX Com… |
| 2026-12-31 07:36:28 | [DylansTechStack.Pro.Communication.WebPush](https://www.nuget.org/packages/DylansTechStack.Pro.Communication.WebPush) | 0.101.0 | Dylan Snel | Sends the push messages of Communication to browsers with Web Push: encryption… |
| 2026-12-31 07:40:41 | [NettyApps.Platform.Core](https://www.nuget.org/packages/NettyApps.Platform.Core) | 1.0.0 | NettyApps | NettyApps platform paketleri için minimal, domain-bağımsız çift dilli (TR/EN) y… |
| 2026-12-31 07:40:46 | [Kern.Testing](https://www.nuget.org/packages/Kern.Testing) | 0.0.3 | Kern Contributors | Testing utilities for Kern .NET 11 monoliths: KernTestApp over WebApplicationFa… |
| 2026-12-31 07:46:39 | [Akka.RavenDB.Common](https://www.nuget.org/packages/Akka.RavenDB.Common) | 1.5.76 | Hibernating Rhinos | The shared RavenDB document store of the Akka.NET RavenDB plugins (persistence,… |
| 2026-12-31 07:46:51 | [Akka.RavenDB.Common.Hosting](https://www.nuget.org/packages/Akka.RavenDB.Common.Hosting) | 1.5.76 | Hibernating Rhinos | Akka.Hosting support for the shared RavenDB document store of the Akka.NET Rave… |
| 2026-12-31 07:47:01 | [Akka.Discovery.RavenDB](https://www.nuget.org/packages/Akka.Discovery.RavenDB) | 1.5.76 | Hibernating Rhinos | RavenDB service discovery implementation for Akka.NET Discovery |
| 2026-12-31 07:56:27 | [VisioForge.CrossPlatform.Core.Android.Adds](https://www.nuget.org/packages/VisioForge.CrossPlatform.Core.Android.Adds) | 2026.12.30 | VisioForge | Additional GStreamer plugins for VisioForge .NET SDKs on Android: WebRTC publis… |
| 2026-12-31 07:58:10 | [DRIT.Xps](https://www.nuget.org/packages/DRIT.Xps) | 26.12.2945 | DR-IT Ltd. | DRIT.Xps is a pure-managed .NET library for reading and writing XPS and OpenXPS… |
| 2026-12-31 07:59:06 | [NativeInvoke.Build](https://www.nuget.org/packages/NativeInvoke.Build) | 1.0.0 | NativeInvoke.Build | Package Description |
| 2026-12-31 08:00:30 | [Ti-Soft.Avalonia.Markdown](https://www.nuget.org/packages/Ti-Soft.Avalonia.Markdown) | 0.1.0 | Artemy Sobolev | Avalonia-контрол MarkdownView — рендеринг Markdown (заголовки, абзацы, списки с… |
| 2026-12-31 08:03:38 | [Mjonir.Templates](https://www.nuget.org/packages/Mjonir.Templates) | 0.1.0 | Dargianz | Scaffold a Mjonir app for Desktop, Browser, Android, and iOS with dotnet new mj… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
