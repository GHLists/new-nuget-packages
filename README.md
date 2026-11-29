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

## Latest list — 2026-11-29 11:20 UTC

New packages created between 2026-11-29 10:19 UTC and 2026-11-29 11:20 UTC.

[Full CSV](data/new-nuget-packages-2026-11-29T11-20-51-177287Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-11-29 10:19:58 | [TerraFluent.Barcode.Reader](https://www.nuget.org/packages/TerraFluent.Barcode.Reader) | 1.5.0 | Saheb Ansari | Reads barcodes and QR codes from images, with no third-party dependencies: QR c… |
| 2026-11-29 10:40:07 | [OmniEurope.Mail](https://www.nuget.org/packages/OmniEurope.Mail) | 1.0.0 | OmniEurope contributors | SMTP sending for .NET applications: text and HTML messages, attachments, batche… |
| 2026-11-29 10:40:29 | [OmniEurope.Identity.Contracts](https://www.nuget.org/packages/OmniEurope.Identity.Contracts) | 1.0.0 | OmniEurope contributors | Request and response types shared by the OmniEurope.Identity server and its Bla… |
| 2026-11-29 10:40:35 | [OmniEurope.Identity](https://www.nuget.org/packages/OmniEurope.Identity) | 1.0.0 | OmniEurope contributors | Accounts, sign-in, sessions, optional organizations, roles and resource permiss… |
| 2026-11-29 10:40:39 | [OmniEurope.Identity.Blazor](https://www.nuget.org/packages/OmniEurope.Identity.Blazor) | 1.0.0 | OmniEurope contributors | Blazor client of OmniEurope.Identity: API client, authentication state with in-… |
| 2026-11-29 10:42:26 | [ITBees.FiservPolcard](https://www.nuget.org/packages/ITBees.FiservPolcard) | 8.0.1 | ITBees.FiservPolcard | Package Description |
| 2026-11-29 10:50:21 | [spectar](https://www.nuget.org/packages/spectar) | 0.0.1 | siddhantsr | spectar |
| 2026-11-29 10:50:23 | [basescale](https://www.nuget.org/packages/basescale) | 0.0.1 | siddhantsr | basescale |
| 2026-11-29 11:02:51 | [Wafish.Plugin.Aggregation](https://www.nuget.org/packages/Wafish.Plugin.Aggregation) | 1.2.0-pre | Wafish Team | Bounded parallel JSON aggregation for Wafish routes. |
| 2026-11-29 11:02:59 | [Wafish.Plugin.ClaimsTransform](https://www.nuget.org/packages/Wafish.Plugin.ClaimsTransform) | 1.2.0-pre | Wafish Team | Validated authenticated claims mappings for Wafish downstream requests. |
| 2026-11-29 11:03:10 | [Wafish.Plugin.ExternalLogin](https://www.nuget.org/packages/Wafish.Plugin.ExternalLogin) | 1.2.0-pre | Wafish Team | OIDC and GitHub visitor sessions and controlled API token forwarding for Wafish. |
| 2026-11-29 11:03:28 | [Wafish.Plugin.Redirect](https://www.nuget.org/packages/Wafish.Plugin.Redirect) | 1.2.0-pre | Wafish Team | Validated route redirects and HTTPS enforcement for Wafish. |
| 2026-11-29 11:03:36 | [Wafish.Plugin.RouteAuthorization](https://www.nuget.org/packages/Wafish.Plugin.RouteAuthorization) | 1.2.0-pre | Wafish Team | Declarative authenticated scope and claim requirements for Wafish routes. |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
