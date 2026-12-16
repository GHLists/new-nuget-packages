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

## Latest list — 2026-12-16 13:19 UTC

New packages created between 2026-12-16 12:20 UTC and 2026-12-16 13:19 UTC.

[Full CSV](data/new-nuget-packages-2026-12-16T13-19-21-571035Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-16 12:20:36 | [Laraue.Telegram.NET.UpdatesQueue.EFCore.PostgreSql](https://www.nuget.org/packages/Laraue.Telegram.NET.UpdatesQueue.EFCore.PostgreSql) | 8.0.0 | Belyanskiy Ilya | Laraue.Telegram.NET updates queue for PostgreSQL via EF Core, shared by several… |
| 2026-12-16 12:22:13 | [Tillor](https://www.nuget.org/packages/Tillor) | 0.3.0 | Tillor BV | Official Tillor API SDK for .NET |
| 2026-12-16 12:30:51 | [PaymentProviders.Api.Chargebee](https://www.nuget.org/packages/PaymentProviders.Api.Chargebee) | 1.0.0 | Roman Lytvyn | .NET client for the Chargebee API |
| 2026-12-16 12:46:37 | [StreamScribe.Tool](https://www.nuget.org/packages/StreamScribe.Tool) | 2.4.1 | Marcin Janczak | StreamScribe protocol inspection and baseline checks. |
| 2026-12-16 12:51:46 | [LuminaUI.Video](https://www.nuget.org/packages/LuminaUI.Video) | 0.8.0 | LuminaUI Contributors | Avalonia video controls with platform-specific playback backends. |
| 2026-12-16 12:55:53 | [Packet.Ax25.OfdmFm](https://www.nuget.org/packages/Packet.Ax25.OfdmFm) | 0.57.0 | Tom Fanning M0LTE and Packet.… | AX.25 helpers shared by OFDM-FM modem hosts: header questions for packet host a… |
| 2026-12-16 13:00:34 | [BridgingIT.DevKit.Presentation.Web.Notifications](https://www.nuget.org/packages/BridgingIT.DevKit.Presentation.Web.Notifications) | 10.0.137 | BridgingIT GmbH | bITdevKit: Empowering developers with modular components for modern application… |
| 2026-12-16 13:03:34 | [HHDev.Timing.PluginSdk](https://www.nuget.org/packages/HHDev.Timing.PluginSdk) | 26.99.7.309-preview | HH Development | Build HH Timing V2 session calculators and WPF displays in one plugin project.… |
| 2026-12-16 13:07:32 | [LuminaUI.Video.Android](https://www.nuget.org/packages/LuminaUI.Video.Android) | 0.8.0 | LuminaUI Contributors | Android Media3 backend for LuminaUI.Video. |
| 2026-12-16 13:07:34 | [LuminaUI.Video.Apple](https://www.nuget.org/packages/LuminaUI.Video.Apple) | 0.8.0 | LuminaUI Contributors | Apple AVFoundation backend for LuminaUI.Video. |
| 2026-12-16 13:07:36 | [LuminaUI.Video.Core](https://www.nuget.org/packages/LuminaUI.Video.Core) | 0.8.0 | LuminaUI Contributors | Shared Avalonia video controls and playback interfaces for LuminaUI.Video. |
| 2026-12-16 13:07:37 | [LuminaUI.Video.Linux](https://www.nuget.org/packages/LuminaUI.Video.Linux) | 0.8.0 | LuminaUI Contributors | Linux libmpv backend for LuminaUI.Video. |
| 2026-12-16 13:10:23 | [Tsabo.Data.Schema.EntityFrameworkCore](https://www.nuget.org/packages/Tsabo.Data.Schema.EntityFrameworkCore) | 1.0.0 | Jeremy Brown | Entity Framework Core schema reader for Tsabo.Data.Schema. Reads a SchemaDefini… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
