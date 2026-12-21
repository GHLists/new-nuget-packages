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

## Latest list — 2026-12-21 21:21 UTC

New packages created between 2026-12-21 20:19 UTC and 2026-12-21 21:21 UTC.

[Full CSV](data/new-nuget-packages-2026-12-21T21-21-48-099827Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-21 20:32:54 | [Shmuelie.Dsc.Tools.DevTools](https://www.nuget.org/packages/Shmuelie.Dsc.Tools.DevTools) | 1.1.0 | Shmueli Englard | Cross-platform DSC v3 CLI and JSON-RPC 2.0 resource tool hosting Shmuelie.Dsc.D… |
| 2026-12-21 20:32:55 | [Shmuelie.Dsc.Tools.FileSystem](https://www.nuget.org/packages/Shmuelie.Dsc.Tools.FileSystem) | 1.1.0 | Shmueli Englard | Cross-platform, NativeAOT-compatible .NET tool hosting Shmuelie.Dsc.FileSystem… |
| 2026-12-21 20:32:56 | [Shmuelie.Dsc.Resources.Shmuelie.DevTools](https://www.nuget.org/packages/Shmuelie.Dsc.Resources.Shmuelie.DevTools) | 1.1.0 | Shmueli Englard | Strongly-typed, NativeAOT-compatible .NET 10 DSC v3 resource models and System.… |
| 2026-12-21 20:32:57 | [Shmuelie.Dsc.Hosting](https://www.nuget.org/packages/Shmuelie.Dsc.Hosting) | 1.1.0 | Shmueli Englard | NativeAOT-compatible .NET 10 hosting library for building dual-transport (CLI a… |
| 2026-12-21 20:32:58 | [Shmuelie.Dsc.Resources.Shmuelie.FileSystem](https://www.nuget.org/packages/Shmuelie.Dsc.Resources.Shmuelie.FileSystem) | 1.1.0 | Shmueli Englard | Strongly-typed, NativeAOT-compatible .NET 10 DSC v3 resource models and System.… |
| 2026-12-21 20:32:59 | [Shmuelie.Dsc.Tools.Windows](https://www.nuget.org/packages/Shmuelie.Dsc.Tools.Windows) | 1.1.0 | Shmueli Englard | Windows DSC v3 CLI and JSON-RPC 2.0 resource tool hosting Shmuelie.Dsc.Windows… |
| 2026-12-21 20:33:00 | [Shmuelie.Dsc.Resources.Shmuelie.Windows](https://www.nuget.org/packages/Shmuelie.Dsc.Resources.Shmuelie.Windows) | 1.1.0 | Shmueli Englard | Strongly-typed, NativeAOT-compatible .NET 10 DSC v3 resource models and System.… |
| 2026-12-21 20:39:31 | [Plus.Results](https://www.nuget.org/packages/Plus.Results) | 1.0.0 | Plus Inovações | Immutable operation results, business errors and explicit composition without r… |
| 2026-12-21 20:40:04 | [Plus.Results.FluentValidation](https://www.nuget.org/packages/Plus.Results.FluentValidation) | 1.0.0 | Plus Inovações | Explicit FluentValidation result conversion for Plus.Results. |
| 2026-12-21 20:58:47 | [WoofWare.CorrectlyRoundedMath](https://www.nuget.org/packages/WoofWare.CorrectlyRoundedMath) | 0.1.1 | PatrickStevens | Correctly rounded elementary functions (the System.Math and System.MathF libm s… |
| 2026-12-21 21:02:57 | [Shazmodan.SecretServer.Configuration](https://www.nuget.org/packages/Shazmodan.SecretServer.Configuration) | 0.1.0 | shazmodan | Unofficial Microsoft.Extensions.Configuration provider that resolves secrets fr… |
| 2026-12-21 21:04:38 | [DrawnUi.Audio](https://www.nuget.org/packages/DrawnUi.Audio) | 1.11.0.10-pre2 | DrawnUi.Audio | Sound for .NET apps and games: a real-time mixer with up to 1024 channels (volu… |
| 2026-12-21 21:10:41 | [PaymentProviders.Api.LiqPay](https://www.nuget.org/packages/PaymentProviders.Api.LiqPay) | 1.0.0 | Roman Lytvyn | .NET client for the LiqPay API |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
