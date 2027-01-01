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

## Latest list — 2027-01-01 01:20 UTC

New packages created between 2027-01-01 00:19 UTC and 2027-01-01 01:20 UTC.

[Full CSV](data/new-nuget-packages-2027-01-01T01-20-48-896779Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2027-01-01 00:22:34 | [JTigerNova.Web.Lib.Service.Admin.Files](https://www.nuget.org/packages/JTigerNova.Web.Lib.Service.Admin.Files) | 13.3.0 | JTiger Nova | File readers for the admin websites |
| 2027-01-01 00:27:30 | [ScpSlModdedTestFramework.NUnit](https://www.nuget.org/packages/ScpSlModdedTestFramework.NUnit) | 0.0.1-beta | VT | NUnit tests that run inside a real SCP: Secret Laboratory server. |
| 2027-01-01 00:27:31 | [ScpSlModdedTestFramework.Runner](https://www.nuget.org/packages/ScpSlModdedTestFramework.Runner) | 0.0.1-beta | VT | Starts an SCP: Secret Laboratory server and runs tests in it. Used by the NUnit… |
| 2027-01-01 00:27:32 | [ScpSlModdedTestFramework.Tool](https://www.nuget.org/packages/ScpSlModdedTestFramework.Tool) | 0.0.1-beta | VT | Installs what ScpSlModdedTestFramework needs: an SCP: Secret Laboratory dedicat… |
| 2027-01-01 00:27:33 | [ScpSlModdedTestFramework.XUnit](https://www.nuget.org/packages/ScpSlModdedTestFramework.XUnit) | 0.0.1-beta | VT | xUnit v3 tests that run inside a real SCP: Secret Laboratory server. |
| 2027-01-01 00:27:33 | [ScpSlModdedTestFramework](https://www.nuget.org/packages/ScpSlModdedTestFramework) | 0.0.1-beta | VT | Tests inside a real SCP: Secret Laboratory server, with dummies and a real modd… |
| 2027-01-01 00:27:34 | [ScpSlModdedTestFramework.MSTest](https://www.nuget.org/packages/ScpSlModdedTestFramework.MSTest) | 0.0.1-beta | VT | MSTest tests that run inside a real SCP: Secret Laboratory server. |
| 2027-01-01 00:32:18 | [Odinson](https://www.nuget.org/packages/Odinson) | 1.0.0 | Zion Sati | Lightning-fast JSON for .NET. Put [Json] on a type and get the reader and write… |
| 2027-01-01 00:55:30 | [EQXMedia.System.Drawing.Skia.Facade](https://www.nuget.org/packages/EQXMedia.System.Drawing.Skia.Facade) | 1.1.2 | Jarno Kamminga | Binary-compatible System.Drawing.Common type-forwarding facade package that red… |
| 2027-01-01 01:04:15 | [ScpModdedRole](https://www.nuget.org/packages/ScpModdedRole) | 0.0.1-beta | VT & Omega Dev Team | New roles for SCP: Secret Laboratory, added and removed while the server runs,… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
