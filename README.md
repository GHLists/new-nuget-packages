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

## Latest list — 2026-11-29 10:19 UTC

New packages created between 2026-11-29 09:19 UTC and 2026-11-29 10:19 UTC.

[Full CSV](data/new-nuget-packages-2026-11-29T10-19-18-108898Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-11-29 09:26:34 | [InkCanvas.PPTAgent.Contracts](https://www.nuget.org/packages/InkCanvas.PPTAgent.Contracts) | 0.1.0 | InkCanvasForClass-net462 Devs | Shared protocol types for the InkCanvas PowerPoint Agent and Linkage Core. |
| 2026-11-29 09:26:37 | [InkCanvas.Linkage.Core](https://www.nuget.org/packages/InkCanvas.Linkage.Core) | 0.1.0 | InkCanvasForClass-net462 Devs | Wrapper for PowerPoint and WPS. |
| 2026-11-29 09:29:11 | [Rider.Cli](https://www.nuget.org/packages/Rider.Cli) | 2.2.0 | ChiranYun | Rider 本机联调 CLI 与网页。 |
| 2026-11-29 09:35:17 | [Twodogs.OptiLib](https://www.nuget.org/packages/Twodogs.OptiLib) | 0.0.1 | Twodogs | Clean, resilient, bilingually documented foundation library mod for Slay the Sp… |
| 2026-11-29 09:40:23 | [HanumanInstitute.MvvmDialogs.Generators](https://www.nuget.org/packages/HanumanInstitute.MvvmDialogs.Generators) | 3.0.0-beta1 | Etienne Charland | Generate compile-time view mappings for MVVM Dialogs. |
| 2026-11-29 09:40:31 | [HanumanInstitute.MvvmDialogs.Maui](https://www.nuget.org/packages/HanumanInstitute.MvvmDialogs.Maui) | 3.0.0-beta1 | Etienne Charland | Navigate views and show framework dialogs from MAUI view models. |
| 2026-11-29 09:40:37 | [HanumanInstitute.MvvmDialogs.Maui.Toolkit](https://www.nuget.org/packages/HanumanInstitute.MvvmDialogs.Maui.Toolkit) | 3.0.0-beta1 | Etienne Charland | Present CommunityToolkit.Maui popups through the MAUI dialog service. |
| 2026-11-29 09:40:39 | [HanumanInstitute.MvvmDialogs.Uno](https://www.nuget.org/packages/HanumanInstitute.MvvmDialogs.Uno) | 3.0.0-beta1 | Etienne Charland | Navigate views and show framework dialogs from Uno Platform view models. |
| 2026-11-29 09:40:42 | [HanumanInstitute.MvvmDialogs.WinUI](https://www.nuget.org/packages/HanumanInstitute.MvvmDialogs.WinUI) | 3.0.0-beta1 | Etienne Charland | Navigate pages, show content dialogs, and file and folder pickers from WinUI 3… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
