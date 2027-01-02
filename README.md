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

## Latest list — 2027-01-02 04:22 UTC

New packages created between 2027-01-02 03:22 UTC and 2027-01-02 04:22 UTC.

[Full CSV](data/new-nuget-packages-2027-01-02T04-22-21-611553Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2027-01-02 03:27:57 | [DadoxKit.Maui](https://www.nuget.org/packages/DadoxKit.Maui) | 0.2.0 | Dadoxi | Bộ control và design token dùng chung cho app .NET MAUI (Android, iOS). |
| 2027-01-02 03:34:00 | [Zero.Ide.Addin.Sdk](https://www.nuget.org/packages/Zero.Ide.Addin.Sdk) | 0.6.0.61 | Damian Suess | Public C# contracts, helpers and MSBuild tooling for creating and packaging Zer… |
| 2027-01-02 03:34:23 | [Zero.Ide.Addin.Templates](https://www.nuget.org/packages/Zero.Ide.Addin.Templates) | 0.6.0.61 | Damian Suess | Project templates for Zero IDE C# add-ins. |
| 2027-01-02 03:41:20 | [UltimateDatetime](https://www.nuget.org/packages/UltimateDatetime) | 2.1.0 | Jay Dweck | Dates and times from the Big Bang to the year 100 billion, with uncertainty, le… |
| 2027-01-02 03:54:04 | [Hand2Note.CssLint](https://www.nuget.org/packages/Hand2Note.CssLint) | 2.15.0 | Hand2Note | Compile-time rules for the CSS of a site: complex selectors, unknown properties… |
| 2027-01-02 04:01:48 | [BekService.LocalPrice](https://www.nuget.org/packages/BekService.LocalPrice) | 1.0.0 | BEK Service Ltd | Shows your visitors an estimate of each price in their own currency. Two tags f… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
