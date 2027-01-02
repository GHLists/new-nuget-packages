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

## Latest list — 2027-01-02 03:22 UTC

New packages created between 2027-01-02 02:20 UTC and 2027-01-02 03:22 UTC.

[Full CSV](data/new-nuget-packages-2027-01-02T03-22-46-251492Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2027-01-02 02:26:45 | [Outer.ResultPattern](https://www.nuget.org/packages/Outer.ResultPattern) | 1.0.0 | OuterWolf | A small, allocation-free Result pattern for controlled errors only (validation,… |
| 2027-01-02 02:26:46 | [Outer.ResultPattern.AspNetCore](https://www.nuget.org/packages/Outer.ResultPattern.AspNetCore) | 1.0.0 | OuterWolf | Turns the results of Outer.ResultPattern into HTTP responses, for Minimal APIs… |
| 2027-01-02 02:34:56 | [Jxls.Npoi.Pdf](https://www.nuget.org/packages/Jxls.Npoi.Pdf) | 4.0.0 | Jxls.Net Contributors | Pure-managed, cross-platform Excel-to-PDF export extension for Jxls.Net (Jxls.N… |
| 2027-01-02 02:34:57 | [Jxls.Npoi.Barcodes](https://www.nuget.org/packages/Jxls.Npoi.Barcodes) | 4.0.0 | Jxls.Net Contributors | Cross-platform QR code rendering extension (jx:qr) for Jxls.Net (Jxls.Npoi), po… |
| 2027-01-02 02:35:03 | [Jxls.Cli](https://www.nuget.org/packages/Jxls.Cli) | 4.0.0 | Jxls.Net Contributors | Command-line tool (jxls) for validating and filling JXLS Excel templates in CI/… |
| 2027-01-02 02:36:43 | [Platform.Maui.Web.WebOS](https://www.nuget.org/packages/Platform.Maui.Web.WebOS) | 0.9.8-beta | aritchie,redth | LG webOS TV apps from Platform.Maui.Web: the remote (arrows move focus, OK pres… |
| 2027-01-02 02:43:10 | [secpac](https://www.nuget.org/packages/secpac) | 1.1.4 | Aarham | Manage API keys, database URLs, tokens, and runtime flags from a structured .se… |
| 2027-01-02 02:47:35 | [MazeFile.MF2.Argon2id](https://www.nuget.org/packages/MazeFile.MF2.Argon2id) | 1.0.0 | MobtaSF | Argon2id password-based 32-byte key derivation for MazeFile.MF2. Provides a sta… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
