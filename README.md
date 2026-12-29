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

## Latest list — 2026-12-29 09:21 UTC

New packages created between 2026-12-29 08:21 UTC and 2026-12-29 09:21 UTC.

[Full CSV](data/new-nuget-packages-2026-12-29T09-21-46-374623Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-29 08:27:08 | [ZenzInfer](https://www.nuget.org/packages/ZenzInfer) | 0.1.0 | nuskey | A fast inference engine for Japanese IME Zenz v3 GGUF models. |
| 2026-12-29 08:35:11 | [Mutualzz.ApiTypes](https://www.nuget.org/packages/Mutualzz.ApiTypes) | 0.1.0 | Mutualzz | Names, numbers and routes of the Mutualzz bot API |
| 2026-12-29 08:42:45 | [ahmedtaha.PsPublisherE2eTest](https://www.nuget.org/packages/ahmedtaha.PsPublisherE2eTest) | 1.0.0-t202612290842… | Dynatrace | Test package for the Promotion Service NuGet publish workflow. Do not use. |
| 2026-12-29 08:46:15 | [Collares.AspNetCore](https://www.nuget.org/packages/Collares.AspNetCore) | 0.0.3 | mrstefangrimm | ASP.NET Core URL helper extensions for Collares HATEOAS responses. |
| 2026-12-29 08:47:45 | [IqdExchangeRates.QamarPlaywright](https://www.nuget.org/packages/IqdExchangeRates.QamarPlaywright) | 1.1.0 | TheKurdishProgrammer | Optional hourly Qamar Alfajr sell quotes for IqdExchangeRates using Playwright… |
| 2026-12-29 09:09:29 | [Docker.DotNet.Enhanced.Ssh](https://www.nuget.org/packages/Docker.DotNet.Enhanced.Ssh) | 4.7.0 | Docker.DotNet.Ssh | A Docker.DotNet transport implementation for SSH Docker Engine connections. |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
