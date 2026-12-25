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

## Latest list — 2026-12-25 23:21 UTC

New packages created between 2026-12-25 22:19 UTC and 2026-12-25 23:21 UTC.

[Full CSV](data/new-nuget-packages-2026-12-25T23-21-09-32433Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-25 22:23:27 | [PyNet.Modules.Paramiko](https://www.nuget.org/packages/PyNet.Modules.Paramiko) | 1.0.0 | Roman Lytvyn | SSH 2 client for .NET with no third-party dependencies: transport, public key,… |
| 2026-12-25 22:30:10 | [Papoi.Npgg.Tools.Web](https://www.nuget.org/packages/Papoi.Npgg.Tools.Web) | 1.0.0 | Papoi | Учебный справочник: PostgreSQL + ASP.NET Core MVC (.NET 9). Unofficial package,… |
| 2026-12-25 22:36:41 | [IpmiSharp](https://www.nuget.org/packages/IpmiSharp) | 1.0.0 | GXR | Pure managed IPMI v1.5 (LAN) and v2.0 (RMCP+/LANPLUS) protocol stack with built… |
| 2026-12-25 22:37:17 | [IpmiSharp.TouchSocket4](https://www.nuget.org/packages/IpmiSharp.TouchSocket4) | 1.0.0 | GXR | TouchSocket 4.3.9+ TCP and UDP transports for IpmiSharp. |
| 2026-12-25 22:39:32 | [OfficeOpenXml.Html](https://www.nuget.org/packages/OfficeOpenXml.Html) | 0.2.0 | https://github.com/Papyrine/O… | Converts HTML to Word and Excel content, as OfficeOpenXml elements for docx and… |
| 2026-12-25 22:46:33 | [Bin.Tasks](https://www.nuget.org/packages/Bin.Tasks) | 0.1.0 | Kots(Константин Телеснин) | Асинхронное событие с автоматическим сбросом и потокобезопасная очередь с уведо… |
| 2026-12-25 22:51:33 | [MobileConcept.Core.Maps](https://www.nuget.org/packages/MobileConcept.Core.Maps) | 0.1.0 | Paulin Laroche | Native map component for .NET MAUI (iOS + Android): a portable NativeMapView co… |
| 2026-12-25 22:55:10 | [PaymentProviders.Api.Elavon](https://www.nuget.org/packages/PaymentProviders.Api.Elavon) | 1.0.0 | Roman Lytvyn | .NET client for the Elavon Payment Gateway (EPG) REST API |
| 2026-12-25 22:58:43 | [vNugetPub](https://www.nuget.org/packages/vNugetPub) | 1.0.0 | Vestigium | Package Description |
| 2026-12-25 22:59:51 | [PaymentProviders.Api.Paysafe](https://www.nuget.org/packages/PaymentProviders.Api.Paysafe) | 1.0.0 | Roman Lytvyn | .NET client for the Paysafe Payments API |
| 2026-12-25 23:04:00 | [PaymentProviders.Api.Barclaycard](https://www.nuget.org/packages/PaymentProviders.Api.Barclaycard) | 1.0.0 | Roman Lytvyn | .NET client for Barclaycard ePDQ |
| 2026-12-25 23:11:34 | [PaymentProviders.Api.Adyen](https://www.nuget.org/packages/PaymentProviders.Api.Adyen) | 1.0.0 | Roman Lytvyn | .NET client for the Adyen APIs |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
