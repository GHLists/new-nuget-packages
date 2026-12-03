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

## Latest list — 2026-12-03 13:19 UTC

New packages created between 2026-12-03 12:22 UTC and 2026-12-03 13:19 UTC.

[Full CSV](data/new-nuget-packages-2026-12-03T13-19-41-466768Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-03 12:23:55 | [DeskMate.Contracts](https://www.nuget.org/packages/DeskMate.Contracts) | 0.1.0 | DeskMate Contributors | Lightweight, zero-dependency protocol adapter and manifest contracts for DeskMa… |
| 2026-12-03 12:28:58 | [LibraryRentalService.dmvkybe](https://www.nuget.org/packages/LibraryRentalService.dmvkybe) | 1.0.0 | dmvkybe | Библиотека расчета стоимости проката книг с учетом льгот читателей |
| 2026-12-03 12:38:52 | [Progmasoft.Tazel.Packaging](https://www.nuget.org/packages/Progmasoft.Tazel.Packaging) | 0.5.0 | Progmasoft | Tazel packages: their identity, reproducible .tazel.tar.xz archives and safe un… |
| 2026-12-03 12:39:46 | [VirtoCommerce.Translate](https://www.nuget.org/packages/VirtoCommerce.Translate) | 0.1.0 | Virto Commerce | Export Virto Commerce catalog product names, descriptions and multilanguage pro… |
| 2026-12-03 12:40:54 | [Teknosol.OperationProgress](https://www.nuget.org/packages/Teknosol.OperationProgress) | 1.0.0 | Teknosol | Non-blocking MassTransit.Mediator operation progress tracking with Memcached 50… |
| 2026-12-03 12:42:51 | [MyLibrary.LR5](https://www.nuget.org/packages/MyLibrary.LR5) | 1.0.0 | ElfimovVlad | My first NuGet package for laboratory work 5 |
| 2026-12-03 13:02:59 | [Alvecta.Utils.WebApiService.AspNetCore](https://www.nuget.org/packages/Alvecta.Utils.WebApiService.AspNetCore) | 11.0.101 | Alvecta | Legacy. The host side of the old WebApi service: MapWebApiService maps a POST e… |
| 2026-12-03 13:03:00 | [Alvecta.Utils.WebApiService.Client](https://www.nuget.org/packages/Alvecta.Utils.WebApiService.Client) | 11.0.101 | Alvecta | Legacy. The client of the old WebApi service: AddWebApiServiceClient registers… |
| 2026-12-03 13:03:01 | [Alvecta.Utils.WebApi](https://www.nuget.org/packages/Alvecta.Utils.WebApi) | 11.0.101 | Alvecta | The wire format a host and a client of use cases over HTTP share: the name a us… |
| 2026-12-03 13:03:05 | [Alvecta.Utils.WebApiService](https://www.nuget.org/packages/Alvecta.Utils.WebApiService) | 11.0.101 | Alvecta | Legacy. What the old WebApi service's host (Alvecta.Utils.WebApiService.AspNetC… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
