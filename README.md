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

## Latest list — 2026-12-22 10:22 UTC

New packages created between 2026-12-22 09:20 UTC and 2026-12-22 10:22 UTC.

[Full CSV](data/new-nuget-packages-2026-12-22T10-22-54-887198Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-22 09:21:45 | [Shared_KafkaOutbox](https://www.nuget.org/packages/Shared_KafkaOutbox) | 1.0.0 | Plexaar | Transactional outbox for Kafka producers (SQL Server): events are written to db… |
| 2026-12-22 09:53:20 | [Assertive.Mocking](https://www.nuget.org/packages/Assertive.Mocking) | 0.2.0 | Assertive.Mocking | Source-generated, AOT-safe mocks with Assertive-grade failure messages. |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
