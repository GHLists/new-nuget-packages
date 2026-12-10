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

## Latest list — 2026-12-10 04:19 UTC

New packages created between 2026-12-10 03:19 UTC and 2026-12-10 04:19 UTC.

[Full CSV](data/new-nuget-packages-2026-12-10T04-19-22-555088Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-10 03:36:19 | [Mochi.UI.Animation](https://www.nuget.org/packages/Mochi.UI.Animation) | 0.1.1 | Javier Sarmiento | Package Description |
| 2026-12-10 03:36:26 | [Mochi.UI.HotReload](https://www.nuget.org/packages/Mochi.UI.HotReload) | 0.1.1 | Javier Sarmiento | Package Description |
| 2026-12-10 03:37:25 | [Kuestenlogik.Bowire.Secrets.AzureKeyVault](https://www.nuget.org/packages/Kuestenlogik.Bowire.Secrets.AzureKeyVault) | 2.14.0 | Kuestenlogik | Bowire secret source for Azure Key Vault — {{akv.my-vault/db-password}} reads a… |
| 2026-12-10 03:37:29 | [Kuestenlogik.Bowire.LearnedMethods](https://www.nuget.org/packages/Kuestenlogik.Bowire.LearnedMethods) | 2.14.0 | Kuestenlogik | Bowire learned methods — forget a method a protocol plugin learned from traffic… |
| 2026-12-10 03:37:36 | [Kuestenlogik.Bowire.SecretSources](https://www.nuget.org/packages/Kuestenlogik.Bowire.SecretSources) | 2.14.0 | Kuestenlogik | Bowire secret sources — lists the external secret stores a request can read fro… |
| 2026-12-10 03:37:38 | [Kuestenlogik.Bowire.Secrets.Vault](https://www.nuget.org/packages/Kuestenlogik.Bowire.Secrets.Vault) | 2.14.0 | Kuestenlogik | Bowire secret source for HashiCorp Vault — {{vault.secret/app#token}} reads a k… |
| 2026-12-10 03:37:43 | [Kuestenlogik.Bowire.Secrets.AwsSecretsManager](https://www.nuget.org/packages/Kuestenlogik.Bowire.Secrets.AwsSecretsManager) | 2.14.0 | Kuestenlogik | Bowire secret source for AWS Secrets Manager — {{awssm.prod/db#password}} reads… |
| 2026-12-10 03:54:51 | [RevokeCNCerts.Core](https://www.nuget.org/packages/RevokeCNCerts.Core) | 0.1.0 | al0rid4l | RevokeCNCerts Core |
| 2026-12-10 03:54:55 | [RevokeCNCerts.Engines](https://www.nuget.org/packages/RevokeCNCerts.Engines) | 0.1.0 | al0rid4l | RevokeCNCerts Engines |
| 2026-12-10 03:55:00 | [RevokeCNCerts.Adapters](https://www.nuget.org/packages/RevokeCNCerts.Adapters) | 0.1.0 | al0rid4l | RevokeCNCerts Adapters |
| 2026-12-10 03:58:13 | [RevokeCNCerts.win-x64](https://www.nuget.org/packages/RevokeCNCerts.win-x64) | 0.1.0 | al0rid4l | RevokeCNCerts Cli |
| 2026-12-10 03:58:14 | [RevokeCNCerts.osx-arm64](https://www.nuget.org/packages/RevokeCNCerts.osx-arm64) | 0.1.0 | al0rid4l | RevokeCNCerts Cli |
| 2026-12-10 03:58:17 | [RevokeCNCerts.linux-x64](https://www.nuget.org/packages/RevokeCNCerts.linux-x64) | 0.1.0 | al0rid4l | RevokeCNCerts Cli |
| 2026-12-10 03:58:18 | [RevokeCNCerts.linux-arm64](https://www.nuget.org/packages/RevokeCNCerts.linux-arm64) | 0.1.0 | al0rid4l | RevokeCNCerts Cli |
| 2026-12-10 03:58:20 | [RevokeCNCerts.any](https://www.nuget.org/packages/RevokeCNCerts.any) | 0.1.0 | al0rid4l | RevokeCNCerts Cli |
| 2026-12-10 03:58:21 | [RevokeCNCerts](https://www.nuget.org/packages/RevokeCNCerts) | 0.1.0 | al0rid4l | RevokeCNCerts Cli |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
