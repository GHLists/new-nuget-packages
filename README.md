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

## Latest list — 2026-12-29 20:21 UTC

New packages created between 2026-12-29 19:23 UTC and 2026-12-29 20:21 UTC.

[Full CSV](data/new-nuget-packages-2026-12-29T20-21-48-862332Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-29 19:27:06 | [Net.Code.DiffMatchPatch.Tool](https://www.nuget.org/packages/Net.Code.DiffMatchPatch.Tool) | 2.2.0 | Jeroen Haegebaert | The netdiff command: review the changes an agent or a colleague proposes to a t… |
| 2026-12-29 19:38:06 | [ScimBridge.Core](https://www.nuget.org/packages/ScimBridge.Core) | 0.0.1 | Robbert | The SCIM 2.0 server for SCIM Bridge: /Users, /Groups and discovery endpoints, t… |
| 2026-12-29 19:38:07 | [ScimBridge.Abstractions](https://www.nuget.org/packages/ScimBridge.Abstractions) | 0.0.1 | Robbert | The connector contract for SCIM Bridge: IUserConnector, IGroupConnector, the SC… |
| 2026-12-29 19:38:07 | [ScimBridge.TestKit](https://www.nuget.org/packages/ScimBridge.TestKit) | 0.0.1 | Robbert | Conformance tests for SCIM Bridge connectors (xUnit v3). Derive from UserConnec… |
| 2026-12-29 19:38:08 | [ScimBridge.Templates](https://www.nuget.org/packages/ScimBridge.Templates) | 0.0.1 | Robbert | dotnet new template for a SCIM Bridge connector: connector library, container h… |
| 2026-12-29 19:40:47 | [C-Sharp-V.ContractHelpers-Debug](https://www.nuget.org/packages/C-Sharp-V.ContractHelpers-Debug) | 1.0.0 | David Le Bansais | Provides helpers for the conditions of C#V contracts. |
| 2026-12-29 19:40:49 | [C-Sharp-V.ContractHelpers](https://www.nuget.org/packages/C-Sharp-V.ContractHelpers) | 1.0.0 | David Le Bansais | Provides helpers for the conditions of C#V contracts. |
| 2026-12-29 19:52:46 | [FastOutbox.Abstractions](https://www.nuget.org/packages/FastOutbox.Abstractions) | 1.0.0 | xllmnd | Core contracts and abstractions for FastOutbox. |
| 2026-12-29 19:52:47 | [FastOutbox.Core](https://www.nuget.org/packages/FastOutbox.Core) | 1.0.0 | xllmnd | Channel-first in-memory outbox engine with startup recovery, retry policies, an… |
| 2026-12-29 19:52:47 | [FastOutbox.EntityFrameworkCore](https://www.nuget.org/packages/FastOutbox.EntityFrameworkCore) | 1.0.0 | xllmnd | Entity Framework Core storage provider and SaveChangesInterceptor for FastOutbo… |
| 2026-12-29 19:52:48 | [FastOutbox.LinqToDB](https://www.nuget.org/packages/FastOutbox.LinqToDB) | 1.0.0 | xllmnd | LinqToDB storage provider and transaction-safe session wrapper for FastOutbox. |
| 2026-12-29 19:53:08 | [Portaqor.Testing](https://www.nuget.org/packages/Portaqor.Testing) | 1.1.2 | Portaqor contributors | Test your Portaqor application for Microsoft Power Pages without a portal or cl… |
| 2026-12-29 19:53:13 | [Portaqor.Tool](https://www.nuget.org/packages/Portaqor.Tool) | 1.1.2 | Portaqor contributors | Run a Portaqor application on your computer with one command: a temporary Postg… |
| 2026-12-29 19:56:00 | [Morion.Graphics.Charts](https://www.nuget.org/packages/Morion.Graphics.Charts) | 1.1.1 | Morion | Pure .NET 10 NativeAOT/WASM-ready charting library built directly on Morion.Gra… |
| 2026-12-29 19:56:02 | [Morion.Graphics.Charts.Native](https://www.nuget.org/packages/Morion.Graphics.Charts.Native) | 1.1.1 | Morion | NativeAOT-ready native window chart views and presenters for Morion.Graphics.Ch… |
| 2026-12-29 19:56:03 | [Morion.Graphics.Charts.WindowsDesktop](https://www.nuget.org/packages/Morion.Graphics.Charts.WindowsDesktop) | 1.1.1 | Morion | Interactive WPF and Windows Forms chart controls powered by Morion.Graphics.Cha… |
| 2026-12-29 20:08:59 | [LParezanin.TrustedPublishingTest](https://www.nuget.org/packages/LParezanin.TrustedPublishingTest) | 1.0.18 | lparezanin | Trusted publishing test package |
| 2026-12-29 20:12:13 | [AdaskoTheBeAsT.Hare.Amqp](https://www.nuget.org/packages/AdaskoTheBeAsT.Hare.Amqp) | 1.0.0 | AdaskoTheBeAsT | Independent, low-allocation AMQP 1.0 client for RabbitMQ® 4.x. RabbitMQ is a tr… |
| 2026-12-29 20:12:19 | [AdaskoTheBeAsT.Hare.DependencyInjection](https://www.nuget.org/packages/AdaskoTheBeAsT.Hare.DependencyInjection) | 1.0.0 | AdaskoTheBeAsT | Dependency injection registration for the AdaskoTheBeAsT.Hare clients for Rabbi… |
| 2026-12-29 20:12:21 | [AdaskoTheBeAsT.Hare.Streams](https://www.nuget.org/packages/AdaskoTheBeAsT.Hare.Streams) | 1.0.0 | AdaskoTheBeAsT | Independent, low-allocation Streams protocol client for RabbitMQ®. RabbitMQ is… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
