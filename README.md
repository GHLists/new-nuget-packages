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

## Latest list — 2026-12-02 08:19 UTC

New packages created between 2026-12-02 07:22 UTC and 2026-12-02 08:19 UTC.

[Full CSV](data/new-nuget-packages-2026-12-02T08-19-39-832272Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-02 07:25:01 | [Polochon.Messaging.SqlServer](https://www.nuget.org/packages/Polochon.Messaging.SqlServer) | 0.7.0 | Shinboku.io | Durable, transactional SQL Server outbox for the Polochon kernel: integration e… |
| 2026-12-02 07:27:12 | [Frun.Cli](https://www.nuget.org/packages/Frun.Cli) | 0.1.0 | Devon Burriss | Package Description |
| 2026-12-02 07:33:46 | [Kuestenlogik.Bowire.Sequence](https://www.nuget.org/packages/Kuestenlogik.Bowire.Sequence) | 2.12.0 | Kuestenlogik | Bowire UI extension — a sequence view of a stream: lifelines per party, an arro… |
| 2026-12-02 07:35:15 | [HAKICODE.Workbench.Plugin.Observability](https://www.nuget.org/packages/HAKICODE.Workbench.Plugin.Observability) | 1.0.11 | HAKICODE | Theo dõi sức khoẻ máy chủ, dịch vụ kết nối, lưu trữ cơ sở dữ liệu, hiệu năng Tr… |
| 2026-12-02 07:37:42 | [Shirabe.Plugins.Abstractions](https://www.nuget.org/packages/Shirabe.Plugins.Abstractions) | 0.1.0 | zimavi | The contract between Shirabe and its plugins: entry point, host API, providers,… |
| 2026-12-02 07:58:15 | [Defra.Livestock.Sdk.FeatureFlags](https://www.nuget.org/packages/Defra.Livestock.Sdk.FeatureFlags) | 0.1.0 | Defra | Client for the Livestock Information Service (LIS) feature flag API: retrieves… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
