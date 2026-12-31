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

## Latest list — 2026-12-31 09:18 UTC

New packages created between 2026-12-31 08:18 UTC and 2026-12-31 09:18 UTC.

[Full CSV](data/new-nuget-packages-2026-12-31T09-18-52-896559Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-31 08:27:36 | [PatrikVolka.OrchardCore.AI.Core](https://www.nuget.org/packages/PatrikVolka.OrchardCore.AI.Core) | 3.0.1.1 | Patrik Volka | Shared AI access for Orchard Core modules. Administrators manage connections to… |
| 2026-12-31 08:38:25 | [GHL.NET](https://www.nuget.org/packages/GHL.NET) | 1.0.0 | stuartsmithkh | C# client for the GoHighLevel (HighLevel) API v2/v3/v4, generated with NSwag fr… |
| 2026-12-31 08:42:51 | [AScript.Generation](https://www.nuget.org/packages/AScript.Generation) | 1.0.0 | rockey627 | Package Description |
| 2026-12-31 08:48:39 | [AlibabaCloud.SDK.Push20261118](https://www.nuget.org/packages/AlibabaCloud.SDK.Push20261118) | 1.0.0 | Alibaba Cloud | Alibaba Cloud Push (20261118) SDK Library for .NET |
| 2026-12-31 08:49:37 | [ALTTPR.ZPackDotNet](https://www.nuget.org/packages/ALTTPR.ZPackDotNet) | 1.0.0 | kan | .NET library for managing ZPack. |
| 2026-12-31 08:50:05 | [Halyard.App](https://www.nuget.org/packages/Halyard.App) | 0.2.0 | Paolo Ghibaudo | Single instance for desktop apps: a second start tells the first one, with its… |
| 2026-12-31 08:53:56 | [MarkdownRenderX.Wpf](https://www.nuget.org/packages/MarkdownRenderX.Wpf) | 12.1.3.10 | RYCBStudio | Markdown rendering control for WPF. Supports headings, lists, blockquotes, synt… |
| 2026-12-31 08:53:57 | [MarkdownRenderX.Wpf.Mermaid](https://www.nuget.org/packages/MarkdownRenderX.Wpf.Mermaid) | 12.1.3.10 | RYCBStudio | Renders ```mermaid fenced code blocks as native diagrams in MarkdownRenderX.Wpf… |
| 2026-12-31 08:53:58 | [MarkdownRenderX.Wpf.Emoji](https://www.nuget.org/packages/MarkdownRenderX.Wpf.Emoji) | 12.1.3.10 | RYCBStudio | GitHub / GitMoji shortcode support for MarkdownRenderX.Wpf. Turns :beer:, :tada… |
| 2026-12-31 09:01:26 | [Compze.CodePolicies.Analyzers](https://www.nuget.org/packages/Compze.CodePolicies.Analyzers) | 0.1.0-beta | Lidbom Solutions AB | Roslyn analyzers that keep your namespaces honest about what is public: interna… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
