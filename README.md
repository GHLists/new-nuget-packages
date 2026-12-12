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

## Latest list — 2026-12-12 21:19 UTC

New packages created between 2026-12-12 20:19 UTC and 2026-12-12 21:19 UTC.

[Full CSV](data/new-nuget-packages-2026-12-12T21-19-17-31927Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-12 20:22:39 | [ArturRios.Billing.Stripe.Gateway](https://www.nuget.org/packages/ArturRios.Billing.Stripe.Gateway) | 0.1.0 | Artur Rios | Stripe behind ArturRios.Billing.Gateway's IPaymentGateway: cards through the Pa… |
| 2026-12-12 20:24:13 | [Pakt.Mcp](https://www.nuget.org/packages/Pakt.Mcp) | 1.0.0 | Mert Eser | MCP server for Pakt: finds the box with the lowest chargeable weight (desi or k… |
| 2026-12-12 20:51:16 | [Codebelt.Agentic.Cli](https://www.nuget.org/packages/Codebelt.Agentic.Cli) | 0.15.0 | gimlichael | The executable capabilities of the Agentic skills by Codebelt, run on demand wi… |
| 2026-12-12 21:03:39 | [Forvalte](https://www.nuget.org/packages/Forvalte) | 1.0.0 | Ingreio | Forvalte billing API client, offline license verification, and webhook verifica… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
