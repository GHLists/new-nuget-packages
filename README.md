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

## Latest list — 2026-12-07 17:19 UTC

New packages created between 2026-12-07 16:22 UTC and 2026-12-07 17:19 UTC.

[Full CSV](data/new-nuget-packages-2026-12-07T17-19-30-49091Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-07 16:24:35 | [McpOnce](https://www.nuget.org/packages/McpOnce) | 0.1.0 | Amir Kellou-Sidhoum | Idempotent tool calls for the official MCP C# SDK: one effect per logical call… |
| 2026-12-07 16:43:49 | [Open.Database.Extensions.Unions](https://www.nuget.org/packages/Open.Database.Extensions.Unions) | 11.0.1 | electricessence | A call that returns a DbResult: the value, None (no row), or the exception that… |
| 2026-12-07 16:46:07 | [Sidub.Platform.Messaging.IsolatedFunction](https://www.nuget.org/packages/Sidub.Platform.Messaging.IsolatedFunction) | 2.0.0 | Sidub Inc. | Package Description |
| 2026-12-07 16:46:11 | [Sidub.Platform.Messaging.StorageQueue](https://www.nuget.org/packages/Sidub.Platform.Messaging.StorageQueue) | 2.0.0 | Sidub Inc. | Package Description |
| 2026-12-07 16:57:57 | [McuImageSigner](https://www.nuget.org/packages/McuImageSigner) | 1.0.9 | josesimoes | A .NET library version of the image signing part of MCUboot's Python imgtool. I… |
| 2026-12-07 16:59:34 | [TKCode.Arc.Monarch](https://www.nuget.org/packages/TKCode.Arc.Monarch) | 1.3.3 | TKCode.Arc contributors | Pure .NET Monarch syntax tokenizer and built-in language definitions extracted… |
| 2026-12-07 17:00:13 | [TKCode.Arc.Blocks.Screens](https://www.nuget.org/packages/TKCode.Arc.Blocks.Screens) | 1.3.3 | TKCode.Arc contributors | Full-page screen compositions for TKCode.Arc: calendars, kanban/project boards,… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
