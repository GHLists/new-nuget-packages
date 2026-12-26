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

## Latest list — 2026-12-26 00:20 UTC

New packages created between 2026-12-25 23:21 UTC and 2026-12-26 00:20 UTC.

[Full CSV](data/new-nuget-packages-2026-12-26T00-20-05-200893Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-25 23:24:53 | [CushtyUI](https://www.nuget.org/packages/CushtyUI) | 0.1.0 | CushtyUI | The CushtyUI framework: desktop apps in C#, drawn on the GPU, published as one… |
| 2026-12-25 23:24:54 | [CushtyUI.Templates](https://www.nuget.org/packages/CushtyUI.Templates) | 0.1.0 | CushtyUI | The dotnet new template for a CushtyUI desktop app. |
| 2026-12-25 23:27:11 | [Freprocom.TypedUnits](https://www.nuget.org/packages/Freprocom.TypedUnits) | 0.1.0 | Freprocom | Units of measure for C#, checked when you build. |
| 2026-12-25 23:27:42 | [Gantry.Secrets.AzureKeyVault](https://www.nuget.org/packages/Gantry.Secrets.AzureKeyVault) | 0.7.0 | Patrick Matthiesen | Azure Key Vault secret provider for Gantry. |
| 2026-12-25 23:28:44 | [PaymentProviders.Api.AmazonPay](https://www.nuget.org/packages/PaymentProviders.Api.AmazonPay) | 1.0.0 | Roman Lytvyn | .NET client for the Amazon Pay API |
| 2026-12-25 23:36:07 | [PaymentProviders.Api.Cashfree](https://www.nuget.org/packages/PaymentProviders.Api.Cashfree) | 1.0.0 | Roman Lytvyn | .NET client for the Cashfree Payment Gateway API |
| 2026-12-26 00:04:18 | [DubUrl.QueryModel](https://www.nuget.org/packages/DubUrl.QueryModel) | 0.1.0 | Cédric L. Charlier | Immutable scalar expressions, predicates and single-source queries for .NET. |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
