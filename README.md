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

## Latest list — 2026-12-01 20:20 UTC

New packages created between 2026-12-01 19:21 UTC and 2026-12-01 20:20 UTC.

[Full CSV](data/new-nuget-packages-2026-12-01T20-20-59-874575Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-01 19:30:16 | [FeTL](https://www.nuget.org/packages/FeTL) | 0.1.0 | mushed Research | Idempotent ETL pipelines in F#: each step gets a hash of its parameters and of… |
| 2026-12-01 19:36:12 | [MetaObjects.AspNetCore](https://www.nuget.org/packages/MetaObjects.AspNetCore) | 1.3.0 | Doug Mealing | The helper runtime the routes MetaObjects generates for ASP.NET Core call: the… |
| 2026-12-01 19:41:37 | [Sashwqzz.MyMathLib](https://www.nuget.org/packages/Sashwqzz.MyMathLib) | 1.0.0 | Александра | Package Description |
| 2026-12-01 19:44:19 | [Pmad.DiffGuard](https://www.nuget.org/packages/Pmad.DiffGuard) | 0.1.0 | Julien Etelain | Git diff security, supply-chain, blast-radius, and cross-model LLM judge CLI gu… |
| 2026-12-01 20:00:36 | [NightCodeForge.Assay](https://www.nuget.org/packages/NightCodeForge.Assay) | 0.1.0 | Pmad | Lightweight zero-VRAM exploratory testing companion for NightCodeForge and stan… |
| 2026-12-01 20:01:28 | [CK.Observable.PersistentDomainDriver](https://www.nuget.org/packages/CK.Observable.PersistentDomainDriver) | 21.0.0 | Signature Code | Package Description |
| 2026-12-01 20:05:03 | [TitanCSA.InterceptorKeyboardMouseRead.Native](https://www.nuget.org/packages/TitanCSA.InterceptorKeyboardMouseRead.Native) | 1.0.11.26 | TitanCSA | Windows x64 C++17 source SDK for Interceptor Keyboard Mouse READ. Install the m… |
| 2026-12-01 20:06:28 | [Musictopia2.BibleBlazorLibrary](https://www.nuget.org/packages/Musictopia2.BibleBlazorLibrary) | 11.0.6 | BibleBlazorLibrary | Package Description |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
