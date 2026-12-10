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

## Latest list — 2026-12-10 01:20 UTC

New packages created between 2026-12-10 00:19 UTC and 2026-12-10 01:20 UTC.

[Full CSV](data/new-nuget-packages-2026-12-10T01-20-06-753279Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-10 00:21:29 | [BTDB.Replication.Node](https://www.nuget.org/packages/BTDB.Replication.Node) | 36.11.0 | Boris Letocha | A ready-made BTDB replication node for ASP.NET Core: one replicated ObjectDB dr… |
| 2026-12-10 00:25:40 | [NServiceBus.Transport.GooglePubSub](https://www.nuget.org/packages/NServiceBus.Transport.GooglePubSub) | 1.0.0 | Particular Software | Google Cloud Pub/Sub support for NServiceBus |
| 2026-12-10 00:30:05 | [NetReporter.Images.Svg](https://www.nuget.org/packages/NetReporter.Images.Svg) | 1.9.0 | Marvin Chinchilla | SVG images for NetReporter: call SvgImages.Register() at startup and an image e… |
| 2026-12-10 00:31:51 | [EfModelDocs.Tool](https://www.nuget.org/packages/EfModelDocs.Tool) | 0.1.1 | Sean Stilwell | Generate documentation from Entity Framework Core models including Mermaid ER d… |
| 2026-12-10 00:42:34 | [PaymentProviders.Api.Square](https://www.nuget.org/packages/PaymentProviders.Api.Square) | 1.0.0 | Roman Lytvyn | .NET client for the Square API |
| 2026-12-10 00:43:29 | [Odyscan.Ody](https://www.nuget.org/packages/Odyscan.Ody) | 0.1.0 | Odyscan Labs | Dependency change detection and auto-remediation platform |
| 2026-12-10 00:46:03 | [VpnHood.Net.Quic.MsQuic.LinuxNative](https://www.nuget.org/packages/VpnHood.Net.Quic.MsQuic.LinuxNative) | 9.0.20 | VpnHood.Net.Quic.MsQuic.Linux… | Prebuilt MsQuic (libmsquic.so.2) for Linux, with OpenSSL linked in, for .NET's… |
| 2026-12-10 01:02:23 | [Koben.Umbraco.Klassify.Core](https://www.nuget.org/packages/Koben.Umbraco.Klassify.Core) | 17.1.1 | Koben Digital | The Klassify taxonomy library for Umbraco without the backoffice: vocabularies… |
| 2026-12-10 01:02:25 | [Koben.Umbraco.Klassify.Web](https://www.nuget.org/packages/Koben.Umbraco.Klassify.Web) | 17.1.1 | Koben Digital | The Klassify backoffice section and everything that answers a request: the Mana… |
| 2026-12-10 01:02:26 | [Koben.Umbraco.Klassify](https://www.nuget.org/packages/Koben.Umbraco.Klassify) | 17.1.1 | Koben Digital | A taxonomy section for the Umbraco backoffice: vocabularies of terms with stabl… |
| 2026-12-10 01:02:27 | [Koben.Umbraco.Klassify.uSync](https://www.nuget.org/packages/Koben.Umbraco.Klassify.uSync) | 17.1.1 | Koben Digital | Syncs Klassify vocabularies and terms through uSync, one file per term, so a ta… |
| 2026-12-10 01:11:25 | [MQDModding.MQDFramework](https://www.nuget.org/packages/MQDModding.MQDFramework) | 0.2.0 | OneAutumnMango | Compile-time reference to the MQDFramework BepInEx 5 plugin and its Core librar… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
