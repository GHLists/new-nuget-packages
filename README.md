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

## Latest list — 2026-12-23 15:22 UTC

New packages created between 2026-12-23 14:19 UTC and 2026-12-23 15:22 UTC.

[Full CSV](data/new-nuget-packages-2026-12-23T15-22-08-418414Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-23 14:19:59 | [minecode.win-x64](https://www.nuget.org/packages/minecode.win-x64) | 0.11.0 | RoyChen | The Windows x64 application payload for minecode. This package is selected by t… |
| 2026-12-23 14:20:00 | [minecode](https://www.nuget.org/packages/minecode) | 0.11.0 | RoyChen | VSCode editor in terminal. Windows x64 .NET tool containing the complete Mineco… |
| 2026-12-23 14:24:11 | [LM-Kit.NET.Backend.OpenVINO](https://www.nuget.org/packages/LM-Kit.NET.Backend.OpenVINO) | 2026.12.2 | LM-Kit Authors | Optional OpenVINO runtime for Intel NPU inference in LM-Kit.NET on Windows and… |
| 2026-12-23 14:27:00 | [LogTide.SDK.Anthropic](https://www.nuget.org/packages/LogTide.SDK.Anthropic) | 0.11.0 | LogTide | Record the calls of the official Anthropic .NET client in LogTide: conversation… |
| 2026-12-23 14:27:01 | [LogTide.SDK.Extensions.AI](https://www.nuget.org/packages/LogTide.SDK.Extensions.AI) | 0.11.0 | LogTide | Record the calls of any Microsoft.Extensions.AI IChatClient in LogTide: convers… |
| 2026-12-23 14:27:01 | [LogTide.SDK.OpenAI](https://www.nuget.org/packages/LogTide.SDK.OpenAI) | 0.11.0 | LogTide | Record the calls of the official OpenAI .NET client in LogTide: conversations,… |
| 2026-12-23 14:27:53 | [CloudL.Application](https://www.nuget.org/packages/CloudL.Application) | 0.8.0 | ByCyanCloud | CloudL 应用层基础设施：领域事件分发与失败策略、容器级对象映射（ICloudLMapper）。 |
| 2026-12-23 14:27:54 | [CloudL.Application.Contracts](https://www.nuget.org/packages/CloudL.Application.Contracts) | 0.8.0 | ByCyanCloud | CloudL 应用层契约：分页 DTO、当前用户/令牌/密码哈希/Refresh Token/登录保护等端口接口。 |
| 2026-12-23 14:27:56 | [CloudL.AspNetCore.HttpClients](https://www.nuget.org/packages/CloudL.AspNetCore.HttpClients) | 0.8.0 | ByCyanCloud | CloudL 第三方 HTTP 客户端封装：基于 IHttpClientFactory 的具名客户端、配置绑定与 IHttpClientService 默认实… |
| 2026-12-23 14:27:57 | [CloudL.AspNetCore.Logging](https://www.nuget.org/packages/CloudL.AspNetCore.Logging) | 0.8.0 | ByCyanCloud | CloudL 请求日志与敏感数据脱敏：ISensitiveDataLogPolicy、SensitiveDataLogPolicy、SensitiveData… |
| 2026-12-23 14:27:58 | [CloudL.AspNetCore.Security](https://www.nuget.org/packages/CloudL.AspNetCore.Security) | 0.8.0 | ByCyanCloud | CloudL 安全实现：JWT 令牌服务、当前用户、PBKDF2 密码哈希、Refresh Token 存储、登录失败保护及账户安全注册入口。 |
| 2026-12-23 14:27:59 | [CloudL.AspNetCore.Web](https://www.nuget.org/packages/CloudL.AspNetCore.Web) | 0.8.0 | ByCyanCloud | CloudL Web 交付约定：统一 ApiResponse、异常映射中间件、验证过滤器、JSON 约定、MVC 注册、CORS、限流与 Swagger。 |
| 2026-12-23 14:28:01 | [CloudL.Domain](https://www.nuget.org/packages/CloudL.Domain) | 0.8.0 | ByCyanCloud | CloudL 领域层：实体与值对象基类、领域事件契约、通用仓储与工作单元契约。 |
| 2026-12-23 14:28:03 | [CloudL.Domain.Shared](https://www.nuget.org/packages/CloudL.Domain.Shared) | 0.8.0 | ByCyanCloud | CloudL 共享内核：常量、业务异常、时间口径（ICloudLClock）、持久化标记与密码工具。 |
| 2026-12-23 14:28:08 | [CloudL.Time](https://www.nuget.org/packages/CloudL.Time) | 0.8.0 | ByCyanCloud | CloudL 时间口径的 DI 注册入口：读取并校验 Time:Clock，向容器注册 ICloudLClock 与 TimeProvider（不依赖 ASP… |
| 2026-12-23 14:29:32 | [Tols.Storage](https://www.nuget.org/packages/Tols.Storage) | 0.1.2 | Tols.Storage | Package Description |
| 2026-12-23 14:29:32 | [Tols.Storage.Azure](https://www.nuget.org/packages/Tols.Storage.Azure) | 0.1.2 | Tols.Storage.Azure | Package Description |
| 2026-12-23 14:29:33 | [Tols.Storage.FileSystem](https://www.nuget.org/packages/Tols.Storage.FileSystem) | 0.1.2 | Tols.Storage.FileSystem | Package Description |
| 2026-12-23 14:29:34 | [Tols.StorageDb](https://www.nuget.org/packages/Tols.StorageDb) | 0.1.3 | Tols.StorageDb | Package Description |
| 2026-12-23 14:33:16 | [Soenneker.Hashing.Blake3.Files](https://www.nuget.org/packages/Soenneker.Hashing.Blake3.Files) | 11.0.17 | Jake Soenneker | Asynchronous BLAKE3 hashing for files and directories |
| 2026-12-23 14:34:57 | [RevitIntelligentChat.Contracts](https://www.nuget.org/packages/RevitIntelligentChat.Contracts) | 0.7.0 | mahach666 | Give the tools of your Revit add-in to the RevitIntelligentChat AI chat: implem… |
| 2026-12-23 14:35:33 | [Zendiator.AspNetCore](https://www.nuget.org/packages/Zendiator.AspNetCore) | 2.0.0 | tkym | Generate ASP.NET Core Minimal API POST endpoints for Zendiator requests. Map ty… |
| 2026-12-23 14:35:34 | [Zendiator.Testing](https://www.nuget.org/packages/Zendiator.Testing) | 2.0.0 | tkym | Unit test Zendiator handlers with generated middleware. Record calls and replac… |
| 2026-12-23 14:36:04 | [CyBtldrHost](https://www.nuget.org/packages/CyBtldrHost) | 1.0.0 | Tran Van Khoa | Pure managed C# implementation of the Cypress/Infineon PSoC Bootloader Host pro… |
| 2026-12-23 14:49:15 | [LoomRunner.Tasks.Azure](https://www.nuget.org/packages/LoomRunner.Tasks.Azure) | 0.7.0 | Loom contributors | Loom tasks for Azure, run through the Azure CLI: azure-login, which signs in as… |
| 2026-12-23 14:49:46 | [MustaphaAmrani.XrmToolBox.DataverseAgentReadiness](https://www.nuget.org/packages/MustaphaAmrani.XrmToolBox.DataverseAgentReadiness) | 1.0.0 | Mustapha Amrani | XrmToolBox tool that checks whether a Dataverse environment is ready for AI age… |
| 2026-12-23 14:50:29 | [Reflag.RuntimeSDK.AzureBlob](https://www.nuget.org/packages/Reflag.RuntimeSDK.AzureBlob) | 0.5.0 | Reflag | Azure Blob Storage fallback provider for the Reflag .NET SDK. |
| 2026-12-23 14:50:30 | [Reflag.RuntimeSDK.Gcs](https://www.nuget.org/packages/Reflag.RuntimeSDK.Gcs) | 0.5.0 | Reflag | Google Cloud Storage fallback provider for the Reflag .NET SDK. |
| 2026-12-23 14:50:31 | [Reflag.RuntimeSDK.Redis](https://www.nuget.org/packages/Reflag.RuntimeSDK.Redis) | 0.5.0 | Reflag | Redis fallback provider for the Reflag .NET SDK. |
| 2026-12-23 14:50:32 | [Reflag.RuntimeSDK.S3](https://www.nuget.org/packages/Reflag.RuntimeSDK.S3) | 0.5.0 | Reflag | Amazon S3 fallback provider for the Reflag .NET SDK. |
| 2026-12-23 14:55:32 | [Glyphplace.Core](https://www.nuget.org/packages/Glyphplace.Core) | 1.0.0 | Glyphplace | Find, extract and replace text and images, or add new content, in PDFs by posit… |
| 2026-12-23 14:55:33 | [Glyphplace.Export](https://www.nuget.org/packages/Glyphplace.Export) | 1.0.0 | Glyphplace | Compiles a Glyphplace template into a ready-to-use .NET assembly with a typed F… |
| 2026-12-23 14:55:34 | [Glyphplace.Licensing](https://www.nuget.org/packages/Glyphplace.Licensing) | 1.0.0 | Glyphplace | The signed license key format used by Glyphplace. Installed automatically with… |
| 2026-12-23 14:56:49 | [Pteri.Sdk](https://www.nuget.org/packages/Pteri.Sdk) | 0.1.0 | Joseph | Local-first Ed25519 message signing, verification and replay-protected envelope… |
| 2026-12-23 15:00:25 | [Soenneker.QuiverQuantitative.OpenApiClient](https://www.nuget.org/packages/Soenneker.QuiverQuantitative.OpenApiClient) | 11.0.1 | Jake Soenneker | A generated OpenAPI client for the Quiver Quantitative alternative data API. |
| 2026-12-23 15:00:26 | [Soenneker.QuiverQuantitative.HttpClients](https://www.nuget.org/packages/Soenneker.QuiverQuantitative.HttpClients) | 11.0.1 | Jake Soenneker | A thread-safe singleton HttpClient for QuiverQuantitative's OpenAPI integration. |
| 2026-12-23 15:03:27 | [Fuaran.UI.Charts3D](https://www.nuget.org/packages/Fuaran.UI.Charts3D) | 0.125.0 | Andrew J. Willshire | Data with three real axes, drawn as a Fuaran.UI Drawing: a surface over a grid… |
| 2026-12-23 15:05:01 | [NetMessageQueue.RabbitMQ](https://www.nuget.org/packages/NetMessageQueue.RabbitMQ) | 2.2.1 | Boris Sotsky (esolCrusador) | RabbitMQ provider for NetMessageQueue (includes the Abstractions and core assem… |
| 2026-12-23 15:05:02 | [NetMessageQueue.Testing](https://www.nuget.org/packages/NetMessageQueue.Testing) | 2.2.1 | Boris Sotsky (esolCrusador) | In-memory test doubles for NetMessageQueue (fake message queue, consumer and in… |
| 2026-12-23 15:08:35 | [Soenneker.QuiverQuantitative.OpenApiClientUtil](https://www.nuget.org/packages/Soenneker.QuiverQuantitative.OpenApiClientUtil) | 11.0.1 | Jake Soenneker | A thread-safe utility for obtaining QuiverQuantitative's OpenApiClient singleto… |
| 2026-12-23 15:08:54 | [TeamMajdata.MajdataNet.Client](https://www.nuget.org/packages/TeamMajdata.MajdataNet.Client) | 1.0.0 | TeamMajdata | Typed HTTP client for the MajdataNET API, including game, organizer and adminis… |
| 2026-12-23 15:12:15 | [Net.Dispatcher.RabbitMQ](https://www.nuget.org/packages/Net.Dispatcher.RabbitMQ) | 0.5.0 | Net.Dispatcher contributors | Publishes the events of Net.Dispatcher from its outbox to a RabbitMQ exchange,… |
| 2026-12-23 15:13:18 | [PaymentProviders.Api.WayForPay](https://www.nuget.org/packages/PaymentProviders.Api.WayForPay) | 1.0.0 | Roman Lytvyn | .NET client for the WayForPay API |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
