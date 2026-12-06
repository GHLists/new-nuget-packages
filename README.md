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

## Latest list — 2026-12-06 02:22 UTC

New packages created between 2026-12-06 01:21 UTC and 2026-12-06 02:22 UTC.

[Full CSV](data/new-nuget-packages-2026-12-06T02-22-16-262874Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-06 01:31:56 | [Soenneker.Cryptography.MLDsa](https://www.nuget.org/packages/Soenneker.Cryptography.MLDsa) | 11.0.1 | Jake Soenneker | ML-DSA digital signatures using the native .NET cryptography provider. |
| 2026-12-06 01:38:16 | [KeyBump](https://www.nuget.org/packages/KeyBump) | 0.2.0 | rkingon | Changelog fragments for repos whose packages ship in lockstep: each change adds… |
| 2026-12-06 01:52:56 | [Aprillz.MewUI.Templates](https://www.nuget.org/packages/Aprillz.MewUI.Templates) | 0.22.1 | Aprillz | dotnet new templates for Aprillz.MewUI desktop and browser apps |
| 2026-12-06 01:56:20 | [ArchitectureKit.Testing](https://www.nuget.org/packages/ArchitectureKit.Testing) | 0.21.0 | the native web GmbH | Given-when-then for the deciders of ArchitectureKit, stored events for tests, a… |
| 2026-12-06 02:02:50 | [Mediana.Images.Xcf](https://www.nuget.org/packages/Mediana.Images.Xcf) | 0.1.78 | Vadim Belov | Managed multimedia building blocks for .NET. |
| 2026-12-06 02:03:22 | [Mediana.Images.Insta360](https://www.nuget.org/packages/Mediana.Images.Insta360) | 0.1.78 | Vadim Belov | Managed multimedia building blocks for .NET. |
| 2026-12-06 02:04:19 | [Mediana.Images.Dicom](https://www.nuget.org/packages/Mediana.Images.Dicom) | 0.1.78 | Vadim Belov | Managed multimedia building blocks for .NET. |
| 2026-12-06 02:10:06 | [Adv76.AspNetCoreSvelteKit.Templates](https://www.nuget.org/packages/Adv76.AspNetCoreSvelteKit.Templates) | 0.1.0 | Adv76 | ASP.NET Core server with a SvelteKit single-page client, wired for development… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
