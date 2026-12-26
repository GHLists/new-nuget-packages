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

## Latest list — 2026-12-26 03:21 UTC

New packages created between 2026-12-26 02:22 UTC and 2026-12-26 03:21 UTC.

[Full CSV](data/new-nuget-packages-2026-12-26T03-21-05-697891Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-26 02:25:03 | [PaymentProviders.Api.Worldpay](https://www.nuget.org/packages/PaymentProviders.Api.Worldpay) | 1.0.0 | Roman Lytvyn | .NET client for the Access Worldpay Payments API |
| 2026-12-26 02:30:02 | [PaymentProviders.Api.Xendit](https://www.nuget.org/packages/PaymentProviders.Api.Xendit) | 1.0.0 | Roman Lytvyn | .NET client for the Xendit API |
| 2026-12-26 02:38:36 | [vReportGen](https://www.nuget.org/packages/vReportGen) | 1.0.0 | Vestigium | Package Description |
| 2026-12-26 02:47:31 | [PulsaMedia](https://www.nuget.org/packages/PulsaMedia) | 0.1.0 | iyulab | Pulsa's ffmpeg module — every Pulsa capability that needs ffmpeg, in one packag… |
| 2026-12-26 02:51:04 | [PaymentProviders.Api.Mollie](https://www.nuget.org/packages/PaymentProviders.Api.Mollie) | 1.0.0 | Roman Lytvyn | .NET client for the Mollie API |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
