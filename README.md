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

## Latest list — 2026-12-19 05:19 UTC

New packages created between 2026-12-19 04:18 UTC and 2026-12-19 05:19 UTC.

[Full CSV](data/new-nuget-packages-2026-12-19T05-19-05-634216Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-19 04:30:53 | [Nucleus.Wiki.Api](https://www.nuget.org/packages/Nucleus.Wiki.Api) | 0.0.1-prerelease | Greg Stefanowich | A library for interacting with the MediaWiki API |
| 2026-12-19 04:31:38 | [Sidub.Platform.Payments.PayPal](https://www.nuget.org/packages/Sidub.Platform.Payments.PayPal) | 2.3.0 | Sidub Inc. | Package Description |
| 2026-12-19 04:41:07 | [Stringlets](https://www.nuget.org/packages/Stringlets) | 0.1.0 | Sir Phillip Tubell | A zero-copy string view: a readonly struct over a string + start + length with… |
| 2026-12-19 04:41:08 | [Stringlets.Embedded](https://www.nuget.org/packages/Stringlets.Embedded) | 0.1.0 | Sir Phillip Tubell | Compiles Stringlet (a zero-copy string view with the System.String API) into yo… |
| 2026-12-19 04:41:55 | [MediaPipeTasksDecision.iOS](https://www.nuget.org/packages/MediaPipeTasksDecision.iOS) | 1.3.0 | Howard Good | .NET iOS bindings for MediaPipe Tasks Decision Library. |
| 2026-12-19 04:55:02 | [Fable.Wgsl.Backend](https://www.nuget.org/packages/Fable.Wgsl.Backend) | 0.1.0 | fradav | WGSL assembler for the Fable.Wgsl DSL: ports the FShade.WGSL backend (types, la… |
| 2026-12-19 04:55:02 | [Fable.Wgsl](https://www.nuget.org/packages/Fable.Wgsl) | 0.1.0 | fradav | 100%-Fable WGSL shader expression DSL (Ast, Emit, Dsl): the eager builder that… |
| 2026-12-19 04:55:03 | [Fable.Browser.WebGPU](https://www.nuget.org/packages/Fable.Browser.WebGPU) | 0.1.0 | fradav | Fable bindings for the WebGPU browser API. |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
