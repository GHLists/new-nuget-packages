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

## Latest list — 2026-12-24 03:21 UTC

New packages created between 2026-12-24 02:19 UTC and 2026-12-24 03:21 UTC.

[Full CSV](data/new-nuget-packages-2026-12-24T03-21-31-760197Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-24 02:35:38 | [DylansTechStack.Pro.Clients.Kvk](https://www.nuget.org/packages/DylansTechStack.Pro.Clients.Kvk) | 0.65.0 | Dylan Snel | Searches the Dutch trade register for Clients, through the Zoeken API of the ch… |
| 2026-12-24 02:35:40 | [DylansTechStack.Pro.Clients.Abstractions](https://www.nuget.org/packages/DylansTechStack.Pro.Clients.Abstractions) | 0.65.0 | Dylan Snel | The values of Clients: the name and the code of a client, a postal address, con… |
| 2026-12-24 02:35:42 | [DylansTechStack.Pro.Clients.Tenancy](https://www.nuget.org/packages/DylansTechStack.Pro.Clients.Tenancy) | 0.65.0 | Dylan Snel | Connects Clients to Tenancy: every new client and every new note gets the curre… |
| 2026-12-24 02:35:44 | [DylansTechStack.Pro.Clients.DataLoaders](https://www.nuget.org/packages/DylansTechStack.Pro.Clients.DataLoaders) | 0.65.0 | Dylan Snel | GreenDonut DataLoaders over the services of Clients: clients by id, by parent,… |
| 2026-12-24 02:35:47 | [DylansTechStack.Pro.Clients.EntityFramework](https://www.nuget.org/packages/DylansTechStack.Pro.Clients.EntityFramework) | 0.65.0 | Dylan Snel | Stores Clients with Entity Framework Core: the tables Clients, ClientContacts,… |
| 2026-12-24 02:35:49 | [DylansTechStack.Pro.Clients](https://www.nuget.org/packages/DylansTechStack.Pro.Clients) | 0.65.0 | Dylan Snel | Clients of an application: organizations and persons with their contact details… |
| 2026-12-24 02:35:55 | [DylansTechStack.Pro.Branding.Abstractions](https://www.nuget.org/packages/DylansTechStack.Pro.Branding.Abstractions) | 0.65.0 | Dylan Snel | The values of Branding: HexColor with its contrast ratio and its OKLCH mix, Bra… |
| 2026-12-24 02:35:57 | [DylansTechStack.Pro.Branding.EntityFramework](https://www.nuget.org/packages/DylansTechStack.Pro.Branding.EntityFramework) | 0.65.0 | Dylan Snel | Stores Branding with Entity Framework Core. The table Branding has one row per… |
| 2026-12-24 02:35:59 | [DylansTechStack.Pro.Branding.DataLoaders](https://www.nuget.org/packages/DylansTechStack.Pro.Branding.DataLoaders) | 0.65.0 | Dylan Snel | A GreenDonut DataLoader that reads the branding per owner through the service o… |
| 2026-12-24 02:36:01 | [DylansTechStack.Pro.Branding](https://www.nuget.org/packages/DylansTechStack.Pro.Branding) | 0.65.0 | Dylan Snel | Stores the branding of an owner, such as a tenant. An owner has a colour per sl… |
| 2026-12-24 02:36:04 | [DylansTechStack.Pro.Audit](https://www.nuget.org/packages/DylansTechStack.Pro.Audit) | 0.65.0 | Dylan Snel | The entries of the audit: who changed which value of which record, and when. Th… |
| 2026-12-24 02:36:06 | [DylansTechStack.Pro.Audit.Abstractions](https://www.nuget.org/packages/DylansTechStack.Pro.Audit.Abstractions) | 0.65.0 | Dylan Snel | The attribute [Audited] for the classes and properties whose changes the audit… |
| 2026-12-24 02:36:09 | [DylansTechStack.Pro.Audit.DataLoaders](https://www.nuget.org/packages/DylansTechStack.Pro.Audit.DataLoaders) | 0.65.0 | Dylan Snel | A GreenDonut DataLoader over the reader of Audit. Each key gives one page of th… |
| 2026-12-24 02:36:11 | [DylansTechStack.Pro.Audit.Tenancy](https://www.nuget.org/packages/DylansTechStack.Pro.Audit.Tenancy) | 0.65.0 | Dylan Snel | Connects Audit to Tenancy. Each entry has the tenant of the changed record. A c… |
| 2026-12-24 02:36:13 | [DylansTechStack.Pro.Audit.EntityFramework](https://www.nuget.org/packages/DylansTechStack.Pro.Audit.EntityFramework) | 0.65.0 | Dylan Snel | Records the changes of properties with [Audited] during the save of Entity Fram… |
| 2026-12-24 02:42:09 | [XmlPdfRenderer.Core](https://www.nuget.org/packages/XmlPdfRenderer.Core) | 4.0.0 | XmlPdfRenderer.Core | Shared XML template parsing and PDF layout models. |
| 2026-12-24 02:42:50 | [XmlPdfRenderer.PdfSharp](https://www.nuget.org/packages/XmlPdfRenderer.PdfSharp) | 4.0.0 | XmlPdfRenderer.PdfSharp | PdfSharp backend for XmlPdfRenderer XML templates. |
| 2026-12-24 02:43:16 | [XmlPdfRenderer.SkiaSharp](https://www.nuget.org/packages/XmlPdfRenderer.SkiaSharp) | 4.0.0 | XmlPdfRenderer.SkiaSharp | SkiaSharp backend for XmlPdfRenderer XML templates. |
| 2026-12-24 02:48:18 | [Namsiz.WPF.Window.Settings](https://www.nuget.org/packages/Namsiz.WPF.Window.Settings) | 1.0.0 | Namsiz.T | 独立可复用的 WPF 设置窗口库：左侧搜索与树状目录、右侧分目录设置页、底部恢复默认/保存/取消与配置路径/校验提示，内置文本、开关、下拉、路径和自定义设置行… |
| 2026-12-24 02:51:29 | [EOmponents.Blazor](https://www.nuget.org/packages/EOmponents.Blazor) | 2.0.0 | Oussama Essamadi | Blazor components for EOmponents, the vivid lightweight stylesheet. |
| 2026-12-24 02:53:38 | [textchart](https://www.nuget.org/packages/textchart) | 0.4.1 | edwinjhlee | Render a data spec as characters — the text backend of the textchart project |
| 2026-12-24 03:09:45 | [GdNet.CQRS](https://www.nuget.org/packages/GdNet.CQRS) | 1.0.0 | GdNet.CQRS | Package Description |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
