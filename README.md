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

## Latest list — 2027-01-02 12:18 UTC

New packages created between 2027-01-02 11:18 UTC and 2027-01-02 12:18 UTC.

[Full CSV](data/new-nuget-packages-2027-01-02T12-18-49-693473Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2027-01-02 11:44:07 | [SCADALGERIA](https://www.nuget.org/packages/SCADALGERIA) | 0.1.0 | SCADALGERIA | Connect a device to SCADALGERIA: send values and receive commands. |
| 2027-01-02 11:44:07 | [Scadalgeria](https://www.nuget.org/packages/Scadalgeria) | 0.1.0 | SCADALGERIA | Connect a device to SCADALGERIA: send values and receive commands. |
| 2027-01-02 11:57:31 | [Andalus.Cryptography.GoogleKms](https://www.nuget.org/packages/Andalus.Cryptography.GoogleKms) | 0.0.3 | Filipe Toscano | Google KMS provider for Andalus, enabling RSA and ECDSA signing operations back… |
| 2027-01-02 12:09:00 | [Jxls.Npoi.Reader](https://www.nuget.org/packages/Jxls.Npoi.Reader) | 5.0.0 | Jxls.Net Contributors | Pure-managed reverse Excel data reader for Jxls.Net (Jxls.Npoi): extract strong… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
