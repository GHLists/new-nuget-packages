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

## Latest list — 2026-12-08 00:20 UTC

New packages created between 2026-12-07 23:20 UTC and 2026-12-08 00:20 UTC.

[Full CSV](data/new-nuget-packages-2026-12-08T00-20-42-680265Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-07 23:22:25 | [Google.Cloud.AgentRegistryEndpoint.V1](https://www.nuget.org/packages/Google.Cloud.AgentRegistryEndpoint.V1) | 1.0.0-beta01 | Google LLC | Agent Registry Endpoint is the localized dataplane API for Agent Registry. |
| 2026-12-07 23:22:27 | [Google.Cloud.UniversalLedger.V1](https://www.nuget.org/packages/Google.Cloud.UniversalLedger.V1) | 1.0.0-beta01 | Google LLC | Universal Ledger API. |
| 2026-12-07 23:24:22 | [Qrdx](https://www.nuget.org/packages/Qrdx) | 0.0.1 | QRdx | The QRdx REST API for .NET: dynamic QR codes, scans, webhooks, barcodes, themes… |
| 2026-12-07 23:30:47 | [OSK.Petra.Godot.Engagements](https://www.nuget.org/packages/OSK.Petra.Godot.Engagements) | 0.1.0 | BlankDev117 | Provides an implementation for engagement damage evaluators for damage sources… |
| 2026-12-07 23:42:13 | [Wolfgang.DbContextBuilder-Core-EF11](https://www.nuget.org/packages/Wolfgang.DbContextBuilder-Core-EF11) | 0.10.0 | Chris Wolfgang | Builds EF Core 11 DbContext instances seeded with test data, on the EF Core InM… |
| 2026-12-07 23:42:45 | [OneDevice.Master.CanOpen.Testing](https://www.nuget.org/packages/OneDevice.Master.CanOpen.Testing) | 3.6.0 | OneDevice.Master.CanOpen.Test… | CANopen node test cases for OneDevice (CiA 301 / CiA 306, EDS-described nodes)… |
| 2026-12-07 23:42:47 | [OneDevice.Master.IoLink.Testing](https://www.nuget.org/packages/OneDevice.Master.IoLink.Testing) | 3.6.0 | OneDevice.Master.IoLink.Testi… | IO-Link device test cases for OneDevice (IO-Link Test Specification 10.032) and… |
| 2026-12-07 23:42:48 | [OneDevice.Master.Testing](https://www.nuget.org/packages/OneDevice.Master.Testing) | 3.6.0 | OneDevice.Master.Testing | Protocol-neutral device test framework for OneDevice: test target interface, de… |
| 2026-12-07 23:49:24 | [RA.Utilities.Yarp.Persistence](https://www.nuget.org/packages/RA.Utilities.Yarp.Persistence) | 10.0.0 | Redon Alla | Provides persistence support for storing and loading YARP (Yet Another Reverse… |
| 2026-12-07 23:56:05 | [Kentico.Xperience.Labs.PublishingCalendar.Admin](https://www.nuget.org/packages/Kentico.Xperience.Labs.PublishingCalendar.Admin) | 1.0.0-prerelease-1 | Kentico Software | Adds a publishing calendar application to the Xperience administration that sho… |
| 2026-12-08 00:08:42 | [CSoft.Avalonia.LinuxDirect](https://www.nuget.org/packages/CSoft.Avalonia.LinuxDirect) | 1.0.0 | CSoft | Reusable evdev input, mouse hotplug, touch, and software DRM/KMS output for Ava… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
