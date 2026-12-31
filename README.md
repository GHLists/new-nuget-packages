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

## Latest list — 2026-12-31 19:22 UTC

New packages created between 2026-12-31 18:19 UTC and 2026-12-31 19:22 UTC.

[Full CSV](data/new-nuget-packages-2026-12-31T19-22-52-567692Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-31 18:26:48 | [Ekom.Leiftur.U18](https://www.nuget.org/packages/Ekom.Leiftur.U18) | 1.0.0 | Vettvangur | Sends completed orders and SMS marketing consent from Ekom to Leiftur, on Umbra… |
| 2026-12-31 18:27:06 | [Ekom.Leiftur](https://www.nuget.org/packages/Ekom.Leiftur) | 1.0.0 | Vettvangur | Sends completed orders and SMS marketing consent from Ekom to Leiftur, on Umbra… |
| 2026-12-31 18:27:19 | [Ekom.Leiftur.U19](https://www.nuget.org/packages/Ekom.Leiftur.U19) | 1.0.0 | Vettvangur | Sends completed orders and SMS marketing consent from Ekom to Leiftur, on Umbra… |
| 2026-12-31 18:31:39 | [Beep.DAL.Faker](https://www.nuget.org/packages/Beep.DAL.Faker) | 1.1.1 | Beep | Package Description |
| 2026-12-31 18:36:25 | [Hyperspace.Automation.Sdk](https://www.nuget.org/packages/Hyperspace.Automation.Sdk) | 0.10.0 | Hakta | Define and preview Hyperspace Automation jobs in C#. |
| 2026-12-31 18:38:59 | [ChalkQL.Sources.Oracle](https://www.nuget.org/packages/ChalkQL.Sources.Oracle) | 0.11.0 | Mark Hammond | The ChalkQL source for Oracle Database 18c and later, through ODP.NET Core: Ora… |
| 2026-12-31 18:39:49 | [ChalkQL.Tds](https://www.nuget.org/packages/ChalkQL.Tds) | 0.11.0 | Mark Hammond | ChalkQL over SQL Server's protocol (TDS), served from the host's ASP.NET Core:… |
| 2026-12-31 18:59:06 | [MondoCore.Model.Country](https://www.nuget.org/packages/MondoCore.Model.Country) | 1.0.0 | Jim Lightfoot | A provider to search country data |
| 2026-12-31 19:00:27 | [PosInformatique.Foundations.Net.Json](https://www.nuget.org/packages/PosInformatique.Foundations.Net.Json) | 1.9.0 | Gilles TOURREAU | Provides a System.Text.Json converter for IP addresses. |
| 2026-12-31 19:00:31 | [PosInformatique.Foundations.Emailing.Smtp](https://www.nuget.org/packages/PosInformatique.Foundations.Emailing.Smtp) | 1.9.0 | Gilles TOURREAU | Provides an IEmailProvider implementation for PosInformatique.Foundations.Email… |
| 2026-12-31 19:00:33 | [PosInformatique.Foundations.Net](https://www.nuget.org/packages/PosInformatique.Foundations.Net) | 1.9.0 | Gilles TOURREAU | Provides a strongly typed network port value. |
| 2026-12-31 19:03:11 | [Majorsilence.Media.PlayerControls](https://www.nuget.org/packages/Majorsilence.Media.PlayerControls) | 27.0.0 | Majorsilence.Media.PlayerCont… | Media player control and server for dotnet. Winforms, avalonia, uno desktop con… |
| 2026-12-31 19:09:36 | [ScriptTaskExecutor.Abstractions](https://www.nuget.org/packages/ScriptTaskExecutor.Abstractions) | 1.0.0 | Adeleh Tamaskani Zahedi | Pure .NET abstractions, models, data type helpers, and sandboxed library loader… |
| 2026-12-31 19:17:08 | [Beskar.Cache.Mqtt](https://www.nuget.org/packages/Beskar.Cache.Mqtt) | 11.1.0 | Marvin Drude | MQTT v5.0 centralized cache invalidation publisher and subscriber adapter for B… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
