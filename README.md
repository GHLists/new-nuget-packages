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

## Latest list — 2026-12-16 04:21 UTC

New packages created between 2026-12-16 03:20 UTC and 2026-12-16 04:21 UTC.

[Full CSV](data/new-nuget-packages-2026-12-16T04-21-28-558729Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-16 03:31:22 | [Hailstorm](https://www.nuget.org/packages/Hailstorm) | 1.0.0 | LoreSoft | Lightweight API testing framework for acceptance and performance tests. |
| 2026-12-16 03:51:01 | [Keel.AspNetCore.ApiContracts](https://www.nuget.org/packages/Keel.AspNetCore.ApiContracts) | 0.2.0 | Keel contributors | Catch breaking API changes in a unit test: reads the contract of an ASP.NET Cor… |
| 2026-12-16 03:51:03 | [Keel.AI.Budgets](https://www.nuget.org/packages/Keel.AI.Budgets) | 0.2.0 | Keel contributors | Cost control for AI calls made through Microsoft.Extensions.AI: per-tenant and… |
| 2026-12-16 03:54:43 | [Meridian.Bacnet.Net.IP](https://www.nuget.org/packages/Meridian.Bacnet.Net.IP) | 0.2.0 | Danushka Chathuranga | BACnet/IP (ASHRAE 135 Annex J) data link for .NET: UDP transport with BVLC enco… |
| 2026-12-16 03:54:44 | [Meridian.Bacnet.IO](https://www.nuget.org/packages/Meridian.Bacnet.IO) | 0.2.0 | Danushka Chathuranga | BACnet (ASHRAE 135-2020) encoding for .NET: allocation-light ASN.1 tag reader/w… |
| 2026-12-16 03:54:44 | [Meridian.Bacnet.Core](https://www.nuget.org/packages/Meridian.Bacnet.Core) | 0.2.0 | Danushka Chathuranga | BACnet (ASHRAE 135-2020) core model for .NET: object identifiers, addresses, pr… |
| 2026-12-16 03:54:45 | [Meridian.Bacnet.Net.SC](https://www.nuget.org/packages/Meridian.Bacnet.Net.SC) | 0.2.0 | Danushka Chathuranga | BACnet Secure Connect (ASHRAE 135 Annex AB) data link for .NET: TLS WebSocket t… |
| 2026-12-16 03:54:45 | [Meridian.Bacnet.Net.Mstp](https://www.nuget.org/packages/Meridian.Bacnet.Net.Mstp) | 0.2.0 | Danushka Chathuranga | BACnet MS/TP (ASHRAE 135 Clause 9) data link for .NET: master and slave nodes,… |
| 2026-12-16 03:54:45 | [Meridian.Bacnet.Client](https://www.nuget.org/packages/Meridian.Bacnet.Client) | 0.2.0 | Danushka Chathuranga | BACnet (ASHRAE 135-2020) client and device stack for .NET: confirmed and unconf… |
| 2026-12-16 04:05:26 | [Softly](https://www.nuget.org/packages/Softly) | 0.1.0 | o0lp | Framework-independent soft assertions for .NET that record every failure, log r… |
| 2026-12-16 04:05:27 | [Softly.XUnit](https://www.nuget.org/packages/Softly.XUnit) | 0.1.0 | o0lp | xUnit (v2) adapter for Softly: per-test soft assertion logging, test output rou… |
| 2026-12-16 04:05:28 | [Softly.NUnit](https://www.nuget.org/packages/Softly.NUnit) | 0.1.0 | o0lp | NUnit adapter for Softly: per-test soft assertion logging, log file attachment,… |
| 2026-12-16 04:05:28 | [Softly.MSTest](https://www.nuget.org/packages/Softly.MSTest) | 0.1.0 | o0lp | MSTest adapter for Softly: per-test soft assertion logging, log file attachment… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
