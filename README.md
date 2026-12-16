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

## Latest list — 2026-12-16 07:19 UTC

New packages created between 2026-12-16 06:21 UTC and 2026-12-16 07:19 UTC.

[Full CSV](data/new-nuget-packages-2026-12-16T07-19-55-508826Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-16 06:24:02 | [TwoPay.Sdk](https://www.nuget.org/packages/TwoPay.Sdk) | 1.0.0 | 2Pay | Official .NET SDK for the 2Pay B2B API: buy and sell USDT for AZN with signed r… |
| 2026-12-16 06:58:14 | [EInvoice.KoSIT](https://www.nuget.org/packages/EInvoice.KoSIT) | 1.2.0 | jochenschultz | Use the official KoSIT scenario engine from .NET and retain the original XML as… |
| 2026-12-16 06:58:16 | [EInvoice.Repair](https://www.nuget.org/packages/EInvoice.Repair) | 1.2.0 | jochenschultz | Review source-bound invoice corrections and revalidate selected changes against… |
| 2026-12-16 07:00:12 | [ISRPO.Sobolev.RentalTools](https://www.nuget.org/packages/ISRPO.Sobolev.RentalTools) | 1.0.0 | Sobolev | Учебный пакет: расчёт суток проката и скидки |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
