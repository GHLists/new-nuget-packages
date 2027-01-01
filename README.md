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

## Latest list — 2027-01-01 16:19 UTC

New packages created between 2027-01-01 15:19 UTC and 2027-01-01 16:19 UTC.

[Full CSV](data/new-nuget-packages-2027-01-01T16-19-12-574025Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2027-01-01 15:21:53 | [HwProbe](https://www.nuget.org/packages/HwProbe) | 1.0.151 | HwProbe | Package Description |
| 2027-01-01 15:22:31 | [Datalake.SSO.Windows](https://www.nuget.org/packages/Datalake.SSO.Windows) | 1.0.151 | Datalake.SSO.Windows | Package Description |
| 2027-01-01 15:30:11 | [SoftBand.OpenBao](https://www.nuget.org/packages/SoftBand.OpenBao) | 0.7.0 | SoftBand | SoftBand OpenBao AppRole and Transit client. |
| 2027-01-01 15:31:38 | [dotnet-pretty](https://www.nuget.org/packages/dotnet-pretty) | 0.1.0 | CSharp-RU | A native C# formatter written in Rust. |
| 2027-01-01 15:41:52 | [WordHaul.Blazor](https://www.nuget.org/packages/WordHaul.Blazor) | 0.1.0 | Michael Gerber | A themable daily word-guessing game for Blazor. Bring your own word list, so th… |
| 2027-01-01 15:41:53 | [LorryRun.Blazor](https://www.nuget.org/packages/LorryRun.Blazor) | 0.1.0 | Michael Gerber | A small, themable endless lorry-driving game for Blazor, with top-down and 3D v… |
| 2027-01-01 15:47:37 | [Veiled.Net.DiscordCompat](https://www.nuget.org/packages/Veiled.Net.DiscordCompat) | 1.0.0 | Veiled Official | Zero-code-change Discord.Net HTTP and Gateway compatibility adapter for Veiled. |
| 2027-01-01 15:47:38 | [Veiled.Net](https://www.nuget.org/packages/Veiled.Net) | 1.0.0 | Veiled Official | Official .NET 8 SDK for the Veiled Bot API v10 (REST, Raw Gateway v10 with zlib… |
| 2027-01-01 15:51:07 | [Lucinda.Storage.Sqlite](https://www.nuget.org/packages/Lucinda.Storage.Sqlite) | 2.0.0 | Lucinda Contributors | Keeps the sessions of Lucinda in an SQLite database. Lucinda encrypts the recor… |
| 2027-01-01 15:51:24 | [Lucinda.Storage.Browser](https://www.nuget.org/packages/Lucinda.Storage.Browser) | 2.0.0 | Lucinda Contributors | Keeps the sessions of Lucinda in the IndexedDB of a browser, for Blazor WebAsse… |
| 2027-01-01 15:51:58 | [Lucinda.Extensions.DependencyInjection](https://www.nuget.org/packages/Lucinda.Extensions.DependencyInjection) | 2.0.0 | Lucinda Contributors | Registers the classes of Lucinda in the service collection of ASP.NET Core, Bla… |
| 2027-01-01 15:52:15 | [Lucinda.BouncyCastle](https://www.nuget.org/packages/Lucinda.BouncyCastle) | 2.0.0 | Lucinda Contributors | Supplies ML-KEM, ML-DSA, X25519 and Ed25519 to Lucinda on platforms where .NET… |
| 2027-01-01 16:04:19 | [Tubatools.FingerprintRepair](https://www.nuget.org/packages/Tubatools.FingerprintRepair) | 1.0.2 | 图吧用户 | 检测并修复 Windows 指纹/生物识别设备：识别 ELAN/Goodix/Synaptics 等指纹硬件，发现错误驱动绑定，重启生物识别服务、重新扫描并纠… |
| 2027-01-01 16:06:50 | [Poyesh.Umbraco.ChessDiagrams](https://www.nuget.org/packages/Poyesh.Umbraco.ChessDiagrams) | 1.0.0 | Poyesh Software | Render a chess position stored in an Umbraco text property as a coordinate tabl… |
| 2027-01-01 16:11:07 | [Doo.Logging.File](https://www.nuget.org/packages/Doo.Logging.File) | 0.5.0-beta | Doo工作室 | Doo.Logging File provider: batched durable text/JSON-line files with period par… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
