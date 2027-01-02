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

## Latest list — 2027-01-02 17:21 UTC

New packages created between 2027-01-02 16:19 UTC and 2027-01-02 17:21 UTC.

[Full CSV](data/new-nuget-packages-2027-01-02T17-21-13-638081Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2027-01-02 16:23:10 | [DotProtector.Hosting](https://www.nuget.org/packages/DotProtector.Hosting) | 0.0.1 | DotProtector | Placeholder that protects nothing. The real DotProtector.Hosting package comes… |
| 2027-01-02 16:23:47 | [DotProtector.Licensing](https://www.nuget.org/packages/DotProtector.Licensing) | 0.0.1 | DotProtector | Placeholder that protects nothing. The real DotProtector.Licensing package come… |
| 2027-01-02 16:24:09 | [DotProtector.MSBuild](https://www.nuget.org/packages/DotProtector.MSBuild) | 0.0.1 | DotProtector | Placeholder that protects nothing. The real DotProtector.MSBuild package comes… |
| 2027-01-02 16:24:30 | [DotProtector.Server](https://www.nuget.org/packages/DotProtector.Server) | 0.0.1 | DotProtector | Placeholder that protects nothing. The real DotProtector.Server package comes f… |
| 2027-01-02 16:24:40 | [manyspeech-cli.win-x64](https://www.nuget.org/packages/manyspeech-cli.win-x64) | 1.0.2 | manyeyes | For console-based speech recognition, it supports local deployment and integrat… |
| 2027-01-02 16:24:42 | [manyspeech-cli.linux-x64](https://www.nuget.org/packages/manyspeech-cli.linux-x64) | 1.0.2 | manyeyes | For console-based speech recognition, it supports local deployment and integrat… |
| 2027-01-02 16:24:44 | [manyspeech-cli.osx-arm64](https://www.nuget.org/packages/manyspeech-cli.osx-arm64) | 1.0.2 | manyeyes | For console-based speech recognition, it supports local deployment and integrat… |
| 2027-01-02 16:24:45 | [manyspeech-cli](https://www.nuget.org/packages/manyspeech-cli) | 1.0.2 | manyeyes | For console-based speech recognition, it supports local deployment and integrat… |
| 2027-01-02 16:24:51 | [DotProtector.Tool](https://www.nuget.org/packages/DotProtector.Tool) | 0.0.1 | DotProtector | Placeholder that protects nothing. The real DotProtector.Tool package comes fro… |
| 2027-01-02 16:25:12 | [DotProtector.Updates](https://www.nuget.org/packages/DotProtector.Updates) | 0.0.1 | DotProtector | Placeholder that protects nothing. The real DotProtector.Updates package comes… |
| 2027-01-02 16:30:33 | [AgredoApplication.Ooui.Maui.Bluetooth](https://www.nuget.org/packages/AgredoApplication.Ooui.Maui.Bluetooth) | 0.15.1-alpha | praeclarum,Agredo | Bluetooth Low Energy in the browser for Ooui.Maui apps on WebAssembly, with Web… |
| 2027-01-02 16:37:38 | [NetCoreBackend.NArchitecture.Core.Rules](https://www.nuget.org/packages/NetCoreBackend.NArchitecture.Core.Rules) | 1.0.0 | Caner Demirkol, Contributors | Provide a condition tree that users write as data: three-valued evaluation, val… |
| 2027-01-02 16:46:06 | [DS.Foundation.Logging.AspNetCore](https://www.nuget.org/packages/DS.Foundation.Logging.AspNetCore) | 8.5.0 | DS.Foundation.Logging.AspNetC… | Integración ASP.NET Core: Serilog con redacción global y Sentry opcional. |
| 2027-01-02 16:55:17 | [madel.cli](https://www.nuget.org/packages/madel.cli) | 1.2.0 | Mohamed Adel | madel CLI - scaffold full-stack .NET 8/9/10 + Angular + Ionic projects with Swa… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
