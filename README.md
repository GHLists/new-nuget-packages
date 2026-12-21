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

## Latest list — 2026-12-21 15:20 UTC

New packages created between 2026-12-21 14:21 UTC and 2026-12-21 15:20 UTC.

[Full CSV](data/new-nuget-packages-2026-12-21T15-20-27-449919Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-21 14:24:45 | [MasonLab.Json.TaggedUnions.OpenApi](https://www.nuget.org/packages/MasonLab.Json.TaggedUnions.OpenApi) | 0.2.0 | MasonLab | OpenAPI schemas for MasonLab.Json.TaggedUnions with Microsoft.AspNetCore.OpenAp… |
| 2026-12-21 14:25:39 | [Plus.Logger](https://www.nuget.org/packages/Plus.Logger) | 1.0.0 | Plus Inovações | Host-composed structured logging with explicit field authorization and sanitiza… |
| 2026-12-21 14:27:19 | [StoreCanvas.Hooks](https://www.nuget.org/packages/StoreCanvas.Hooks) | 0.7.1 | Datapad | Sends StoreCanvas shop events to CampaignCanvas and Vouch. |
| 2026-12-21 14:27:20 | [StoreCanvas.Notifications.Email](https://www.nuget.org/packages/StoreCanvas.Notifications.Email) | 0.7.1 | Datapad | Order emails for StoreCanvas, sent over SMTP or saved as files. |
| 2026-12-21 14:27:20 | [StoreCanvas.Automate](https://www.nuget.org/packages/StoreCanvas.Automate) | 0.7.1 | Datapad | Gives Umbraco Automate a trigger for each StoreCanvas shop event: an order paid… |
| 2026-12-21 14:27:21 | [StoreCanvas.Notifications.CampaignCanvas](https://www.nuget.org/packages/StoreCanvas.Notifications.CampaignCanvas) | 0.7.1 | Datapad | Gives StoreCanvas's emails the look of a CampaignCanvas email theme, and sends… |
| 2026-12-21 14:27:21 | [StoreCanvas.Mcp](https://www.nuget.org/packages/StoreCanvas.Mcp) | 0.7.1 | Datapad | An MCP server in the Umbraco site, at /storecanvas/mcp, so the shop owner's AI… |
| 2026-12-21 14:27:22 | [StoreCanvas.Fulfillment.Gelato](https://www.nuget.org/packages/StoreCanvas.Fulfillment.Gelato) | 0.7.1 | Datapad | Sends paid StoreCanvas orders to Gelato to print and ship. |
| 2026-12-21 14:27:23 | [StoreCanvas.Shipping.FlatRate](https://www.nuget.org/packages/StoreCanvas.Shipping.FlatRate) | 0.7.1 | Datapad | Shipping for StoreCanvas: one rate, free above an order total. |
| 2026-12-21 14:27:23 | [StoreCanvas.Payments.PayPal](https://www.nuget.org/packages/StoreCanvas.Payments.PayPal) | 0.7.1 | Datapad | Payments through PayPal Checkout for StoreCanvas. |
| 2026-12-21 14:27:24 | [StoreCanvas.Shipping.Sendcloud](https://www.nuget.org/packages/StoreCanvas.Shipping.Sendcloud) | 0.7.1 | Datapad | Carrier rates at checkout and shipping labels through Sendcloud for StoreCanvas. |
| 2026-12-21 14:27:25 | [StoreCanvas.Tax.EuropeanUnion](https://www.nuget.org/packages/StoreCanvas.Tax.EuropeanUnion) | 0.7.1 | Datapad | EU VAT for StoreCanvas: the shop's own rates, or the buyer's country's rate und… |
| 2026-12-21 14:27:25 | [StoreCanvas.Tax.Custom](https://www.nuget.org/packages/StoreCanvas.Tax.Custom) | 0.7.1 | Datapad | A tax for StoreCanvas with your own name, rates and countries. |
| 2026-12-21 14:27:26 | [StoreCanvas.Tax.Canada](https://www.nuget.org/packages/StoreCanvas.Tax.Canada) | 0.7.1 | Datapad | Canadian GST/HST for StoreCanvas, by the province in the postal code, with PST… |
| 2026-12-21 14:27:27 | [StoreCanvas.Umbraco](https://www.nuget.org/packages/StoreCanvas.Umbraco) | 0.7.1 | Datapad | An online shop in Umbraco 17. Products and categories live in Content, and the… |
| 2026-12-21 14:27:27 | [StoreCanvas.Tax.Netherlands](https://www.nuget.org/packages/StoreCanvas.Tax.Netherlands) | 0.7.1 | Datapad | Dutch BTW for StoreCanvas: 21%, 9% and 0%. |
| 2026-12-21 14:27:28 | [StoreCanvas.Inventory.Simple](https://www.nuget.org/packages/StoreCanvas.Inventory.Simple) | 0.7.1 | Datapad | Stock per SKU for StoreCanvas, taken when an order is paid. |
| 2026-12-21 14:27:29 | [StoreCanvas.Core](https://www.nuget.org/packages/StoreCanvas.Core) | 0.7.1 | Datapad | The core of StoreCanvas: catalog, cart, checkout, orders, money and totals, and… |
| 2026-12-21 14:27:29 | [StoreCanvas.Fulfillment.Printify](https://www.nuget.org/packages/StoreCanvas.Fulfillment.Printify) | 0.7.1 | Datapad | Sends paid StoreCanvas orders to Printify to print and ship. |
| 2026-12-21 14:27:30 | [StoreCanvas.Payments.Mollie](https://www.nuget.org/packages/StoreCanvas.Payments.Mollie) | 0.7.1 | Datapad | Payments through Mollie, like iDEAL \| Wero, for StoreCanvas. |
| 2026-12-21 14:27:31 | [StoreCanvas.Fulfillment.Printful](https://www.nuget.org/packages/StoreCanvas.Fulfillment.Printful) | 0.7.1 | Datapad | Sends paid StoreCanvas orders to Printful to print and ship. |
| 2026-12-21 14:27:31 | [StoreCanvas.Payments.BankTransfer](https://www.nuget.org/packages/StoreCanvas.Payments.BankTransfer) | 0.7.1 | Datapad | Payment by bank transfer for StoreCanvas: the shopper transfers the money, and… |
| 2026-12-21 14:27:32 | [StoreCanvas.Offers](https://www.nuget.org/packages/StoreCanvas.Offers) | 0.7.1 | Datapad | Offers for StoreCanvas: an amount or percentage off, 3 for 2, combinations, gif… |
| 2026-12-21 14:27:32 | [StoreCanvas.Shipping.Shippo](https://www.nuget.org/packages/StoreCanvas.Shipping.Shippo) | 0.7.1 | Datapad | Carrier rates at checkout, shipping labels and address checks through Shippo fo… |
| 2026-12-21 14:27:33 | [StoreCanvas.Storefront](https://www.nuget.org/packages/StoreCanvas.Storefront) | 0.7.1 | Datapad | The shop's pages for StoreCanvas on Umbraco 17: the Block Grid blocks, catalog,… |
| 2026-12-21 14:27:34 | [StoreCanvas.Tax.UnitedStates](https://www.nuget.org/packages/StoreCanvas.Tax.UnitedStates) | 0.7.1 | Datapad | US sales tax for StoreCanvas: the state's rate by ZIP code, with your own rate… |
| 2026-12-21 14:27:34 | [StoreCanvas.Payments.Stripe](https://www.nuget.org/packages/StoreCanvas.Payments.Stripe) | 0.7.1 | Datapad | Payments through Stripe Checkout for StoreCanvas, with the shop or Link as the… |
| 2026-12-21 14:27:35 | [StoreCanvas.Catalog.Shopify](https://www.nuget.org/packages/StoreCanvas.Catalog.Shopify) | 0.7.1 | Datapad | Imports products from a Shopify store into StoreCanvas. |
| 2026-12-21 14:31:35 | [MasonLab.Vault.RabbitMQ](https://www.nuget.org/packages/MasonLab.Vault.RabbitMQ) | 0.3.0 | MasonLab | Dynamic RabbitMQ users from the HashiCorp Vault or OpenBao RabbitMQ secrets eng… |
| 2026-12-21 14:31:37 | [MasonLab.Vault.Redis](https://www.nuget.org/packages/MasonLab.Vault.Redis) | 0.3.0 | MasonLab | Rotating Redis ACL credentials from the HashiCorp Vault or OpenBao database sec… |
| 2026-12-21 14:34:03 | [RanScheduler.Job](https://www.nuget.org/packages/RanScheduler.Job) | 0.2.2 | RanScheduler contributors | RanScheduler 的任务契约库（IJob、IJobExecuteContext 与执行结果类型），编写自定义任务只需引用它。 |
| 2026-12-21 14:34:07 | [RanScheduler.Core](https://www.nuget.org/packages/RanScheduler.Core) | 0.2.2 | RanScheduler contributors | RanScheduler 分布式任务调度引擎核心库（调度、执行、集群与日志契约）。 |
| 2026-12-21 14:34:09 | [RanScheduler.SerilogProvider](https://www.nuget.org/packages/RanScheduler.SerilogProvider) | 0.2.2 | RanScheduler contributors | RanScheduler 的 Serilog 日志提供程序（控制台 / 文件 / MySQL sink）。 |
| 2026-12-21 14:35:08 | [Active.Abp.EntityFrameworkCore](https://www.nuget.org/packages/Active.Abp.EntityFrameworkCore) | 1.0.0 | Abp.EntityFrameworkCore | Abp.EntityFrameworkCore |
| 2026-12-21 14:38:23 | [Active.Abp.ZeroCore.EntityFrameworkCore](https://www.nuget.org/packages/Active.Abp.ZeroCore.EntityFrameworkCore) | 1.0.0 | Abp.ZeroCore.EntityFrameworkC… | Abp.ZeroCore.EntityFrameworkCore |
| 2026-12-21 14:38:44 | [Skyline.DataMiner.Tools.QActionHelperGenerator](https://www.nuget.org/packages/Skyline.DataMiner.Tools.QActionHelperGenerator) | 1.0.4 | SkylineCommunications | CLI tool that generates QAction_Helper.cs from a DataMiner protocol.xml file. |
| 2026-12-21 14:47:25 | [Hipcall.Sdk](https://www.nuget.org/packages/Hipcall.Sdk) | 1.0.8 | Abdulvahap Fansa, Hipcall | Hipcall API'leri ile entegrasyon sağlamak için resmi C# .NET 8 SDK'si. OAuth2 d… |
| 2026-12-21 14:52:40 | [BlazorSugar](https://www.nuget.org/packages/BlazorSugar) | 1.0.0 | Edwin Abreu & BlazorSugar Con… | Modern, accessible, compound Blazor component library styled with Tailwind CSS… |
| 2026-12-21 14:52:50 | [Qorkv.Client](https://www.nuget.org/packages/Qorkv.Client) | 1.7.0 | QorKV Contributors | Zero-dependency async RESP2/3 .NET client for QorKV (Core Key-Value Engine). |
| 2026-12-21 14:54:54 | [Duckpanel](https://www.nuget.org/packages/Duckpanel) | 0.1.0 | duckpanel | Duckpanel analytics and error reporting for .NET and Unity. |
| 2026-12-21 14:56:41 | [JT808.Protocol.Extensions.GBT28787](https://www.nuget.org/packages/JT808.Protocol.Extensions.GBT28787) | 0.7.0 | 算神 | 基于JT808协议的GB/T 28787-2023城市公共汽电车车载智能终端与调度中心间数据通信协议(公交业务)扩展 |
| 2026-12-21 15:03:23 | [ResulTus.Resilience](https://www.nuget.org/packages/ResulTus.Resilience) | 0.1.0 | ResulTus Contributors | ResulTus - High-performance Result Pattern library for .NET |
| 2026-12-21 15:07:39 | [ResulTus.Resilience.DependencyInjection](https://www.nuget.org/packages/ResulTus.Resilience.DependencyInjection) | 0.1.0 | ResulTus Contributors | ResulTus - High-performance Result Pattern library for .NET |
| 2026-12-21 15:10:34 | [NoesisVision.TechToolkit.Persistence](https://www.nuget.org/packages/NoesisVision.TechToolkit.Persistence) | 0.3.0 | NoesisVision | Persistence patterns that Noesis skills write .NET code with: a unit of work bo… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
