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

## Latest list — 2026-12-24 11:19 UTC

New packages created between 2026-12-24 10:22 UTC and 2026-12-24 11:19 UTC.

[Full CSV](data/new-nuget-packages-2026-12-24T11-19-17-996421Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-24 10:24:24 | [WowUI.Sdk](https://www.nuget.org/packages/WowUI.Sdk) | 0.1.7 | WowUI Team | MSBuild Project SDK for WowUI supporting both root (<Project Sdk="WowUI.Sdk/...… |
| 2026-12-24 10:24:47 | [WowUI.Desktop.DevTools](https://www.nuget.org/packages/WowUI.Desktop.DevTools) | 0.1.7 | WowUI Team | Development-only Desktop F12 DevTools and dual-path Hot Reload host integration… |
| 2026-12-24 10:25:06 | [WowUI.Mobile.DevTools](https://www.nuget.org/packages/WowUI.Mobile.DevTools) | 0.1.7 | WowUI Team | Development-only Mobile remote Chrome F12 DevTools host integration for WowUI.M… |
| 2026-12-24 10:25:38 | [BulletsForHumanity.Scribe.Templates](https://www.nuget.org/packages/BulletsForHumanity.Scribe.Templates) | 0.6.3 | Max Obrist | Templates for `dotnet new`: a library with your own C# rules, code fixes and so… |
| 2026-12-24 10:25:38 | [BulletsForHumanity.Scribe.Fixes](https://www.nuget.org/packages/BulletsForHumanity.Scribe.Fixes) | 0.6.3 | Max Obrist | Code fixes for the rules of Scribe shapes: change modifiers, add what is missin… |
| 2026-12-24 10:25:40 | [BulletsForHumanity.Scribe.Testing](https://www.nuget.org/packages/BulletsForHumanity.Scribe.Testing) | 0.6.3 | Max Obrist | Test helpers for Roslyn analyzers, incremental generators and code fixes. Works… |
| 2026-12-24 10:35:44 | [LoadLoop](https://www.nuget.org/packages/LoadLoop) | 1.0.0 | Grzegorz Blok | Small load test engine for .NET. Write scenarios in C#; get throughput and dura… |
| 2026-12-24 10:40:50 | [OpenCarlinko](https://www.nuget.org/packages/OpenCarlinko) | 0.1.0 | Shaun Jansen Van Nieuwenhuizen | Unofficial client for the CarLinko cloud (Chery, Omoda, Jaecoo, iCAUR, Lepas),… |
| 2026-12-24 10:42:54 | [DevoAgent.Connector](https://www.nuget.org/packages/DevoAgent.Connector) | 1.0.0 | Devofast | Expose les fonctions d'une API de projet à DevoAgent (manifeste, appels signés,… |
| 2026-12-24 10:46:34 | [AtomUI.GalleryKit.Desktop](https://www.nuget.org/packages/AtomUI.GalleryKit.Desktop) | 6.4.0 | Qinware Technologies Ltd. | Reusable navigation, showcase controls and code preview for AtomUI desktop and… |
| 2026-12-24 10:46:36 | [AtomUI.GalleryKit.Desktop.Generator](https://www.nuget.org/packages/AtomUI.GalleryKit.Desktop.Generator) | 6.4.0 | Qinware Technologies Ltd. | Roslyn source generator for Desktop GalleryKit showcase code snippets. |
| 2026-12-24 10:53:06 | [SharedViews](https://www.nuget.org/packages/SharedViews) | 17.0.0 | Lantzify | Edit the views Umbraco doesn't show you, from the backoffice. |
| 2026-12-24 10:55:55 | [Montemdraco.Core.Data.Files](https://www.nuget.org/packages/Montemdraco.Core.Data.Files) | 2026.2.0-alpha0090 | Montemdraco | Package Description |
| 2026-12-24 10:58:55 | [Com.Mauimazing.Haptics](https://www.nuget.org/packages/Com.Mauimazing.Haptics) | 0.1.2 | mauimazing | Haptics for .NET MAUI: one IHapticPlayer API for Android, iOS, Mac Catalyst and… |
| 2026-12-24 11:02:01 | [AuroraScienceHub.Integrations.PcIndexOrgClient](https://www.nuget.org/packages/AuroraScienceHub.Integrations.PcIndexOrgClient) | 1.10.0 | Aleksei Ermilov,Alexander Nik… | Provides an HTTP client for the Polar Cap South (PCS) quick-look index publishe… |
| 2026-12-24 11:06:41 | [TooPayZ.JsonCore](https://www.nuget.org/packages/TooPayZ.JsonCore) | 1.0.5 | TooPayZ | A reusable JSON configuration and serialization library. |
| 2026-12-24 11:07:49 | [Montemdraco.Core.BrowserAdapter](https://www.nuget.org/packages/Montemdraco.Core.BrowserAdapter) | 2026.2.0-alpha0090 | Montemdraco | Package Description |
| 2026-12-24 11:07:51 | [Montemdraco.Core.BrowserAdapter.Playwright](https://www.nuget.org/packages/Montemdraco.Core.BrowserAdapter.Playwright) | 2026.2.0-alpha0090 | Montemdraco | Package Description |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
