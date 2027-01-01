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

## Latest list — 2027-01-01 07:19 UTC

New packages created between 2027-01-01 06:21 UTC and 2027-01-01 07:19 UTC.

[Full CSV](data/new-nuget-packages-2027-01-01T07-19-58-711542Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2027-01-01 06:45:54 | [AmbesaSql](https://www.nuget.org/packages/AmbesaSql) | 1.0.0 | Sergi Ortiz Gómez | The engine of AmbesaSQL®, the SQL database that returns complete objects as nes… |
| 2027-01-01 06:46:41 | [AmbesaSql.Storage.Disk](https://www.nuget.org/packages/AmbesaSql.Storage.Disk) | 1.0.0 | Sergi Ortiz Gómez | The storage on disk of AmbesaSQL®, the SQL database that returns complete objec… |
| 2027-01-01 06:47:09 | [AmbesaSql.Cryptography.DotNet](https://www.nuget.org/packages/AmbesaSql.Cryptography.DotNet) | 1.0.0 | Sergi Ortiz Gómez | The cryptography of .NET for AmbesaSQL®, the SQL database that returns complete… |
| 2027-01-01 06:47:33 | [AmbesaSql.Randomness.DotNet](https://www.nuget.org/packages/AmbesaSql.Randomness.DotNet) | 1.0.0 | Sergi Ortiz Gómez | The random values of .NET for AmbesaSQL®, the SQL database that returns complet… |
| 2027-01-01 06:48:05 | [AmbesaSql.Gpu](https://www.nuget.org/packages/AmbesaSql.Gpu) | 1.0.0 | Sergi Ortiz Gómez | AmbesaSQL® computes the distances of its exact vector search on the GPU when it… |
| 2027-01-01 06:48:29 | [AmbesaSql.Disk](https://www.nuget.org/packages/AmbesaSql.Disk) | 1.0.0 | Sergi Ortiz Gómez | AmbesaSQL®, the SQL database that returns complete objects as nested JSON, insi… |
| 2027-01-01 06:48:52 | [AmbesaSql.Storage.Memory](https://www.nuget.org/packages/AmbesaSql.Storage.Memory) | 1.0.0 | Sergi Ortiz Gómez | The storage in memory of AmbesaSQL®, the SQL database that returns complete obj… |
| 2027-01-01 06:49:22 | [AmbesaSql.Memory](https://www.nuget.org/packages/AmbesaSql.Memory) | 1.0.0 | Sergi Ortiz Gómez | AmbesaSQL®, the SQL database that returns complete objects as nested JSON, in m… |
| 2027-01-01 06:49:44 | [AmbesaSql.Storage.Browser](https://www.nuget.org/packages/AmbesaSql.Storage.Browser) | 1.0.0 | Sergi Ortiz Gómez | The storage in the browser of AmbesaSQL®, the SQL database that returns complet… |
| 2027-01-01 06:50:10 | [AmbesaSql.Cryptography.Browser](https://www.nuget.org/packages/AmbesaSql.Cryptography.Browser) | 1.0.0 | Sergi Ortiz Gómez | The cryptography of the browser for AmbesaSQL®, the SQL database that returns c… |
| 2027-01-01 06:50:43 | [AmbesaSql.Browser](https://www.nuget.org/packages/AmbesaSql.Browser) | 1.0.0 | Sergi Ortiz Gómez | AmbesaSQL®, the SQL database that returns complete objects as nested JSON, insi… |
| 2027-01-01 06:51:03 | [AmbesaSql.Users](https://www.nuget.org/packages/AmbesaSql.Users) | 1.0.0 | Sergi Ortiz Gómez | The users, roles and permissions of AmbesaSQL® Server inside an application tha… |
| 2027-01-01 06:51:21 | [AmbesaSql.Data.Embedded](https://www.nuget.org/packages/AmbesaSql.Data.Embedded) | 1.0.0 | Sergi Ortiz Gómez | The engine of AmbesaSQL® inside the application for its ADO.NET provider, Ambes… |
| 2027-01-01 06:52:54 | [NewCap.Net.TokenGenerator](https://www.nuget.org/packages/NewCap.Net.TokenGenerator) | 20270101.1.0 | NewCap.Net.TokenGenerator | Generate, decode, and validate NewCap FormsAuthentication-format tickets. |
| 2027-01-01 07:01:59 | [Teppen.AspNetCore.Auth](https://www.nuget.org/packages/Teppen.AspNetCore.Auth) | 0.1.0 | IT-TEPPEN | Sign in to ASP.NET Core apps with the IT-TEPPEN auth app, and serve APIs to oth… |
| 2027-01-01 07:08:48 | [Kadr](https://www.nuget.org/packages/Kadr) | 1.0.0 | Damian Tarnowski | Safe handling of user-uploaded photos for .NET, in pure C#: strict format allow… |
| 2027-01-01 07:12:03 | [SECTL.Sdk](https://www.nuget.org/packages/SECTL.Sdk) | 0.1.0 | SECTL | SECTL 客户端 SDK，支持 OAuth、云存储、内容、统计、集控和软件分发。 |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
