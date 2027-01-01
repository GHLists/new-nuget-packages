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

## Latest list — 2027-01-01 13:19 UTC

New packages created between 2027-01-01 12:20 UTC and 2027-01-01 13:19 UTC.

[Full CSV](data/new-nuget-packages-2027-01-01T13-19-03-811048Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2027-01-01 12:21:03 | [KYS.Library.Pdf](https://www.nuget.org/packages/KYS.Library.Pdf) | 1.0.0 | Yong Shun | Common PDF utilities made by Yong Shun. |
| 2027-01-01 12:21:03 | [KYS.Library.Excel](https://www.nuget.org/packages/KYS.Library.Excel) | 1.0.0 | Yong Shun | Common Excel utilities made by Yong Shun. |
| 2027-01-01 12:21:04 | [KYS.Library.Qr](https://www.nuget.org/packages/KYS.Library.Qr) | 1.0.0 | Yong Shun | Common QR utilities made by Yong Shun. |
| 2027-01-01 12:21:04 | [KYS.AspNetCore.Library](https://www.nuget.org/packages/KYS.AspNetCore.Library) | 1.0.0 | Yong Shun | Common ASP.NET Core utilities made by Yong Shun. |
| 2027-01-01 12:21:04 | [KYS.Library.Zip](https://www.nuget.org/packages/KYS.Library.Zip) | 1.0.0 | Yong Shun | Common Zip utilities made by Yong Shun. |
| 2027-01-01 12:21:04 | [KYS.EFCore.Library](https://www.nuget.org/packages/KYS.EFCore.Library) | 1.0.0 | Yong Shun | Common EF Core utilities made by Yong Shun. |
| 2027-01-01 12:21:05 | [KYS.Library](https://www.nuget.org/packages/KYS.Library) | 1.0.0 | Yong Shun | Common .NET utilities made by Yong Shun. |
| 2027-01-01 12:29:25 | [Ohtohs.Templates](https://www.nuget.org/packages/Ohtohs.Templates) | 1.0.0 | Ohtohs | A barebones ASP.NET Core Razor Pages template without Bootstrap or jQuery. |
| 2027-01-01 13:03:33 | [NeVA_DiffChecker](https://www.nuget.org/packages/NeVA_DiffChecker) | 1.0.0 | Sanjay Pandey | Compares two versions of a text and shows the line and word differences as HTML… |
| 2027-01-01 13:09:25 | [MechFaber.CadKernel.SolidCore](https://www.nuget.org/packages/MechFaber.CadKernel.SolidCore) | 0.3.8 | Argentron Technologies | Exact solid modelling for .NET on the solidcore CAD kernel: booleans, fillets,… |
| 2027-01-01 13:14:01 | [RedisSaga](https://www.nuget.org/packages/RedisSaga) | 0.1.0 | Matanel Gordon | In-process .NET saga orchestration with Redis checkpoints, compensation, worker… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
