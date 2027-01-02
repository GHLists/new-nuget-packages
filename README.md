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

## Latest list — 2027-01-02 00:21 UTC

New packages created between 2027-01-01 23:21 UTC and 2027-01-02 00:21 UTC.

[Full CSV](data/new-nuget-packages-2027-01-02T00-21-01-603059Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2027-01-01 23:22:12 | [Eluvion.Pushkin](https://www.nuget.org/packages/Eluvion.Pushkin) | 0.5.0 | Meerownymous | Sends a push to a phone as a step of an Eluvion use case, through Pushkin. |
| 2027-01-01 23:26:48 | [DCoding.Xml.Cli](https://www.nuget.org/packages/DCoding.Xml.Cli) | 1.4.0 | d-coding | Community command-line tool for checking and running XSLT and XQuery. |
| 2027-01-01 23:39:49 | [Alethic.AspNetCore.SystemWeb](https://www.nuget.org/packages/Alethic.AspNetCore.SystemWeb) | 1.0.0 | Jerome Haltom | Serves classic ASP.NET (System.Web) applications from an ASP.NET Core host, on… |
| 2027-01-02 00:05:53 | [KlutzyNinja.Retrocore](https://www.nuget.org/packages/KlutzyNinja.Retrocore) | 0.1.0 | Jeremy W Kuhne | Retrocore's debug host and command line: retrocore build builds a project's ret… |
| 2027-01-02 00:10:50 | [G9Speech](https://www.nuget.org/packages/G9Speech) | 0.1.0 | Iman Kari | Speech to text inside any .NET program, on this machine and with no network: Pe… |
| 2027-01-02 00:10:53 | [G9Speech.AspNetCore](https://www.nuget.org/packages/G9Speech.AspNetCore) | 0.1.0 | Iman Kari | Your own speech server with one line: G9Speech behind the OpenAI transcription… |
| 2027-01-02 00:15:09 | [Okisioli.Teacups.UI.Themes.Avalonia](https://www.nuget.org/packages/Okisioli.Teacups.UI.Themes.Avalonia) | 0.1.0 | Okisioli | Opt-in styling for Avalonia Fluent applications, with rounded controls and a li… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
