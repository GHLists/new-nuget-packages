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

## Latest list — 2027-01-01 09:21 UTC

New packages created between 2027-01-01 08:19 UTC and 2027-01-01 09:21 UTC.

[Full CSV](data/new-nuget-packages-2027-01-01T09-21-46-815322Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2027-01-01 08:27:56 | [SnapApp.AspNetCore.ImageEditor](https://www.nuget.org/packages/SnapApp.AspNetCore.ImageEditor) | 1.0.0 | SnapApp | Review a screenshot before uploading it in an ASP.NET Core form. Paste, drop or… |
| 2027-01-01 08:36:51 | [SoftwareExtravaganza.Whizbang.Central.AzureKeyVault](https://www.nuget.org/packages/SoftwareExtravaganza.Whizbang.Central.AzureKeyVault) | 0.8901.0 | Phil Carbone | Azure Key Vault for the Whizbang central service: the key encryption key every… |
| 2027-01-01 08:37:11 | [SoftwareExtravaganza.Whizbang.Storage.AzureBlob](https://www.nuget.org/packages/SoftwareExtravaganza.Whizbang.Storage.AzureBlob) | 0.8901.0 | Phil Carbone | Azure Blob Storage for Whizbang: message body offload (claim check) and event a… |
| 2027-01-01 08:37:18 | [SoftwareExtravaganza.Whizbang.Central.Client](https://www.nuget.org/packages/SoftwareExtravaganza.Whizbang.Central.Client) | 0.8901.0 | Phil Carbone | The Whizbang central-service client: the subject key store every service reache… |
| 2027-01-01 08:37:20 | [SoftwareExtravaganza.Whizbang.Central](https://www.nuget.org/packages/SoftwareExtravaganza.Whizbang.Central) | 0.8901.0 | Phil Carbone | The Whizbang central service: the one place every service reaches subject keys… |
| 2027-01-01 08:39:38 | [LuceneSharp.Analysis.Az](https://www.nuget.org/packages/LuceneSharp.Analysis.Az) | 27.1.10093 | Apache Lucene contributors an… | Azerbaijani analysis: snowball stemming analyzer with Azerbaijani stop words. |
| 2027-01-01 08:58:15 | [SkiaUi.Maui.Charts](https://www.nuget.org/packages/SkiaUi.Maui.Charts) | 1.23.0 | Rafal Kukla | Drawn charts for SkiaUi.Maui: line, area, bar and stacked bar series with axes,… |
| 2027-01-01 09:10:21 | [DotNetProjects.ACadSharp](https://www.nuget.org/packages/DotNetProjects.ACadSharp) | 4.0.0 | DomCr, DotNetProjects | DotNetProjects fork of ACadSharp for reading and writing DWG and DXF files, mai… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
