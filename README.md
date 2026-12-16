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

## Latest list — 2026-12-16 10:21 UTC

New packages created between 2026-12-16 09:22 UTC and 2026-12-16 10:21 UTC.

[Full CSV](data/new-nuget-packages-2026-12-16T10-21-06-549428Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-16 09:32:08 | [VL.JohnnyLee](https://www.nuget.org/packages/VL.JohnnyLee) | 1.0.2 | Simon Weckert | Transform your display into an interactive portal that responds seamlessly to y… |
| 2026-12-16 09:36:48 | [Levee.ApiAccess](https://www.nuget.org/packages/Levee.ApiAccess) | 0.17.0 | rkingon | Built for agents. Governed by architecture: wrong code fails the build with the… |
| 2026-12-16 09:36:49 | [Levee.ApiAccess.Host](https://www.nuget.org/packages/Levee.ApiAccess.Host) | 0.17.0 | rkingon | Built for agents. Governed by architecture: wrong code fails the build with the… |
| 2026-12-16 09:36:55 | [Levee.Events](https://www.nuget.org/packages/Levee.Events) | 0.17.0 | rkingon | Built for agents. Governed by architecture: wrong code fails the build with the… |
| 2026-12-16 09:36:58 | [Levee.Identity.Host](https://www.nuget.org/packages/Levee.Identity.Host) | 0.17.0 | rkingon | Built for agents. Governed by architecture: wrong code fails the build with the… |
| 2026-12-16 09:36:59 | [Levee.Inbound](https://www.nuget.org/packages/Levee.Inbound) | 0.17.0 | rkingon | Built for agents. Governed by architecture: wrong code fails the build with the… |
| 2026-12-16 09:37:00 | [Levee.Inbound.Host](https://www.nuget.org/packages/Levee.Inbound.Host) | 0.17.0 | rkingon | Built for agents. Governed by architecture: wrong code fails the build with the… |
| 2026-12-16 09:37:01 | [Levee.Invitations](https://www.nuget.org/packages/Levee.Invitations) | 0.17.0 | rkingon | Built for agents. Governed by architecture: wrong code fails the build with the… |
| 2026-12-16 09:37:04 | [Levee.Pages](https://www.nuget.org/packages/Levee.Pages) | 0.17.0 | rkingon | Built for agents. Governed by architecture: wrong code fails the build with the… |
| 2026-12-16 09:37:05 | [Levee.Plans](https://www.nuget.org/packages/Levee.Plans) | 0.17.0 | rkingon | Built for agents. Governed by architecture: wrong code fails the build with the… |
| 2026-12-16 09:37:09 | [Levee.Webhooks](https://www.nuget.org/packages/Levee.Webhooks) | 0.17.0 | rkingon | Built for agents. Governed by architecture: wrong code fails the build with the… |
| 2026-12-16 09:44:39 | [TremvikPaymentsSDK](https://www.nuget.org/packages/TremvikPaymentsSDK) | 2.0.0 | Tremvik | The Tremvik Payments API covers accounts, payment methods, card and bank paymen… |
| 2026-12-16 09:50:06 | [MunalThapa710NepaliCalendar.SambatKit](https://www.nuget.org/packages/MunalThapa710NepaliCalendar.SambatKit) | 1.0.0 | NepaliCalendar.SambatKit | Convert and validate Bikram Sambat and Gregorian dates in .NET. |
| 2026-12-16 10:07:03 | [Biwwy.WebApi.Template](https://www.nuget.org/packages/Biwwy.WebApi.Template) | 1.0.0 | Abubakar Rafique | Multi-layer .NET Web API template supporting net8.0 to net10.0 |
| 2026-12-16 10:12:23 | [BccCode.BusinessProcesses](https://www.nuget.org/packages/BccCode.BusinessProcesses) | 0.1.2 | BCC | Business processes as chapters of Wolverine's Event Model: each with an owner,… |
| 2026-12-16 10:12:24 | [BccCode.BusinessProcesses.Testing](https://www.nuget.org/packages/BccCode.BusinessProcesses.Testing) | 0.1.2 | BCC | The rules of BccCode.BusinessProcesses, run from an app's integration tests: no… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
