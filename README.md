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

## Latest list — 2026-12-08 12:19 UTC

New packages created between 2026-12-08 11:19 UTC and 2026-12-08 12:19 UTC.

[Full CSV](data/new-nuget-packages-2026-12-08T12-19-56-188245Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-08 11:19:29 | [Access.It.FastEndpoints.OpenApi](https://www.nuget.org/packages/Access.It.FastEndpoints.OpenApi) | 11.0.3 | Access-It Tech Lead Task Force | OpenApi features for Fastendpoints (Microsoft.AspNetCore.OpenApi based) |
| 2026-12-08 11:41:50 | [Abstractions.Integrations.StatensVegvesen.VehicleData](https://www.nuget.org/packages/Abstractions.Integrations.StatensVegvesen.VehicleData) | 5.0.0 | Abstractions AS | Looks up vehicles registered in Norway in the vehicle register of Statens vegve… |
| 2026-12-08 11:41:52 | [Abstractions.Integrations.StatensVegvesen.VehicleData.Models](https://www.nuget.org/packages/Abstractions.Integrations.StatensVegvesen.VehicleData.Models) | 5.0.0 | Abstractions AS | The models of the vehicle register of Statens vegvesen, which Abstractions.Inte… |
| 2026-12-08 11:48:51 | [Duffinvestor.VerifiableLog](https://www.nuget.org/packages/Duffinvestor.VerifiableLog) | 0.1.0 | Gareth Evans | Tamper-evident audit logs for .NET: Merkle-tree hashing (RFC 6962/9162), signed… |
| 2026-12-08 11:49:57 | [DevelApp.JsonSubschemaForm.Blazor](https://www.nuget.org/packages/DevelApp.JsonSubschemaForm.Blazor) | 0.1.1 | DevelApp.ai ApS | Blazor adapter for the json-subschema-form core: JsfForm, JsfNode, and the defa… |
| 2026-12-08 11:49:57 | [DevelApp.JsonSubschemaForm.Core](https://www.nuget.org/packages/DevelApp.JsonSubschemaForm.Core) | 0.1.1 | DevelApp.ai ApS | Framework-agnostic form engine: JSON Schema splitting, validation, data ownersh… |
| 2026-12-08 11:51:08 | [Starcloud.Stellaria](https://www.nuget.org/packages/Starcloud.Stellaria) | 0.1.0 | 星云创新 (Nebula Innovation) | Starcloud.Stellaria（群星框架）：最小插件内核——插件描述、依赖解析、服务注册、贡献点、事件总线与信任裁决。无平台依赖。 |
| 2026-12-08 11:55:38 | [JTDev.Firebase.Analytics](https://www.nuget.org/packages/JTDev.Firebase.Analytics) | 0.1.0-beta | JTDev | Firebase Analytics (Google Analytics 4) for Blazor WebAssembly: log events, set… |
| 2026-12-08 11:55:39 | [JTDev.Firebase](https://www.nuget.org/packages/JTDev.Firebase) | 0.1.0-beta | JTDev | Firebase for Blazor WebAssembly: configures a Firebase app through the Firebase… |
| 2026-12-08 12:04:26 | [Atc.Aspire.Hosting](https://www.nuget.org/packages/Atc.Aspire.Hosting) | 1.1.0 | atc-net | General-purpose extension methods for the Aspire AppHost: external services wit… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
