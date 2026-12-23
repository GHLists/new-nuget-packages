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

## Latest list — 2026-12-23 20:22 UTC

New packages created between 2026-12-23 19:21 UTC and 2026-12-23 20:22 UTC.

[Full CSV](data/new-nuget-packages-2026-12-23T20-22-44-802478Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-23 19:25:23 | [KemyPay](https://www.nuget.org/packages/KemyPay) | 0.1.0 | KemyPay Team | Official .NET library of the KemyPay API. Get paid in crypto by customers anywh… |
| 2026-12-23 19:25:24 | [KemyPay.AspNetCore](https://www.nuget.org/packages/KemyPay.AspNetCore) | 0.1.0 | KemyPay Team | ASP.NET Core integration of the official KemyPay .NET library: AddKemyPay() for… |
| 2026-12-23 19:34:54 | [DylansTechStack.Pro.Membership.DataLoaders](https://www.nuget.org/packages/DylansTechStack.Pro.Membership.DataLoaders) | 0.63.0 | Dylan Snel | A GreenDonut DataLoader over the member service: the members of a resource, rea… |
| 2026-12-23 19:40:52 | [Reeve.PluginNative](https://www.nuget.org/packages/Reeve.PluginNative) | 1.14.1 | grzonu | The contract between Reeve and a native plugin: the operations either side asks… |
| 2026-12-23 19:43:58 | [Kuestenlogik.Surgewave.Client.Abstractions](https://www.nuget.org/packages/Kuestenlogik.Surgewave.Client.Abstractions) | 0.8.0 | Kuestenlogik | What a library needs to use a Surgewave client without bringing one: the client… |
| 2026-12-23 19:44:00 | [Kuestenlogik.Surgewave.Api.Grpc.Mapping](https://www.nuget.org/packages/Kuestenlogik.Surgewave.Api.Grpc.Mapping) | 0.8.0 | Kuestenlogik | Translates records and error codes to the messages of the Surgewave gRPC API, f… |
| 2026-12-23 19:44:07 | [Kuestenlogik.Surgewave.Api.Mcp](https://www.nuget.org/packages/Kuestenlogik.Surgewave.Api.Mcp) | 0.8.0 | Kuestenlogik | MCP server of the Surgewave broker. Every call of the gRPC API is a tool, read… |
| 2026-12-23 19:44:14 | [Kuestenlogik.Surgewave.Broker.Api](https://www.nuget.org/packages/Kuestenlogik.Surgewave.Broker.Api) | 0.8.0 | Kuestenlogik | The gRPC and REST API of a Surgewave broker, for whatever host runs it: the sur… |
| 2026-12-23 19:44:15 | [Kuestenlogik.Surgewave.Client.Hosting](https://www.nuget.org/packages/Kuestenlogik.Surgewave.Client.Hosting) | 0.8.0 | Kuestenlogik | Registers Surgewave producers and consumers with dependency injection, for appl… |
| 2026-12-23 19:46:34 | [GeoMag.WMM](https://www.nuget.org/packages/GeoMag.WMM) | 1.1.0 | Oleksandr Pavlov | Thread-safe, zero-dependency .NET implementation of the NOAA/BGS World Magnetic… |
| 2026-12-23 19:59:13 | [XenoAtom.Qmp](https://www.nuget.org/packages/XenoAtom.Qmp) | 1.0.0 | Alexandre Mutel | Controls QEMU from .NET with its machine protocol (QMP): run commands, follow e… |
| 2026-12-23 20:01:31 | [Platformus.Content.Admin](https://www.nuget.org/packages/Platformus.Content.Admin) | 6.0.0-beta1 | Dmitry Sikorsky | The content sections of the Platformus admin panel: the objects, the menus, the… |
| 2026-12-23 20:01:33 | [Platformus.Content.Api](https://www.nuget.org/packages/Platformus.Content.Api) | 6.0.0-beta1 | Dmitry Sikorsky | The REST API of the Platformus content: the objects of the classes defined in t… |
| 2026-12-23 20:01:35 | [Platformus.Content.Api.Dto](https://www.nuget.org/packages/Platformus.Content.Api.Dto) | 6.0.0-beta1 | Dmitry Sikorsky | The DTOs of the Platformus content API (Magicalizer DTOs): the objects, the men… |
| 2026-12-23 20:01:37 | [Platformus.Content.Api.OpenApi](https://www.nuget.org/packages/Platformus.Content.Api.OpenApi) | 6.0.0-beta1 | Dmitry Sikorsky | Describes the Platformus content API in the OpenAPI documents of the app: the p… |
| 2026-12-23 20:01:39 | [Platformus.Content.Data](https://www.nuget.org/packages/Platformus.Content.Data) | 6.0.0-beta1 | Dmitry Sikorsky | The database of the Platformus content (Entity Framework Core): the mapping of… |
| 2026-12-23 20:01:41 | [Platformus.Content.Data.Entities](https://www.nuget.org/packages/Platformus.Content.Data.Entities) | 6.0.0-beta1 | Dmitry Sikorsky | The entities of the Platformus content: the objects and their properties, the m… |
| 2026-12-23 20:01:43 | [Platformus.Content.Domain.Models](https://www.nuget.org/packages/Platformus.Content.Domain.Models) | 6.0.0-beta1 | Dmitry Sikorsky | The models of the Platformus content (Magicalizer models): the objects, the men… |
| 2026-12-23 20:01:46 | [Platformus.Content.Domain.Services](https://www.nuget.org/packages/Platformus.Content.Domain.Services) | 6.0.0-beta1 | Dmitry Sikorsky | The services of the Platformus content: the objects of the classes and their va… |
| 2026-12-23 20:01:48 | [Platformus.Content.Shared](https://www.nuget.org/packages/Platformus.Content.Shared) | 6.0.0-beta1 | Dmitry Sikorsky | The member types of the Platformus content (text, HTML, numbers, dates, boolean… |
| 2026-12-23 20:01:52 | [Platformus.Core.Admin.Hosting](https://www.nuget.org/packages/Platformus.Core.Admin.Hosting) | 6.0.0-beta1 | Dmitry Sikorsky | Hosts the Platformus admin panel (Blazor WebAssembly) in the ASP.NET Core app a… |
| 2026-12-23 20:01:58 | [Platformus.Core.Api.OpenApi](https://www.nuget.org/packages/Platformus.Core.Api.OpenApi) | 6.0.0-beta1 | Dmitry Sikorsky | Describes the Platformus core API in the OpenAPI documents of the app: the auth… |
| 2026-12-23 20:02:00 | [Platformus.Core.Data](https://www.nuget.org/packages/Platformus.Core.Data) | 6.0.0-beta1 | Dmitry Sikorsky | The database of the Platformus core (Entity Framework Core): the mapping of the… |
| 2026-12-23 20:02:06 | [Platformus.Core.Domain.Services](https://www.nuget.org/packages/Platformus.Core.Domain.Services) | 6.0.0-beta1 | Dmitry Sikorsky | The services of the Platformus core: the files and their storage, the authentic… |
| 2026-12-23 20:02:08 | [Platformus.Core.Shared](https://www.nuget.org/packages/Platformus.Core.Shared) | 6.0.0-beta1 | Dmitry Sikorsky | The constants shared by the Platformus core and its admin panel: the permission… |
| 2026-12-23 20:02:10 | [Platformus.Files](https://www.nuget.org/packages/Platformus.Files) | 6.0.0-beta1 | Dmitry Sikorsky | Delivers the Platformus files: the public and private files by their URLs, and… |
| 2026-12-23 20:02:13 | [Platformus.FileStorage.AzureBlob](https://www.nuget.org/packages/Platformus.FileStorage.AzureBlob) | 6.0.0-beta1 | Dmitry Sikorsky | Keeps the Platformus files in a container of Azure Blob Storage. |
| 2026-12-23 20:02:15 | [Platformus.FileStorage.S3](https://www.nuget.org/packages/Platformus.FileStorage.S3) | 6.0.0-beta1 | Dmitry Sikorsky | Keeps the Platformus files in a bucket of Amazon S3 or a compatible service. |
| 2026-12-23 20:02:17 | [Platformus.Installation.Admin](https://www.nuget.org/packages/Platformus.Installation.Admin) | 6.0.0-beta1 | Dmitry Sikorsky | The installation page of the Platformus admin panel. |
| 2026-12-23 20:02:19 | [Platformus.Installation.Api](https://www.nuget.org/packages/Platformus.Installation.Api) | 6.0.0-beta1 | Dmitry Sikorsky | Installs a Platformus app: creates the first administrator from the configurati… |
| 2026-12-23 20:02:23 | [Platformus.Templates](https://www.nuget.org/packages/Platformus.Templates) | 6.0.0-beta1 | Dmitry Sikorsky | The template of a Platformus app (dotnet new platformus): a website with the co… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
