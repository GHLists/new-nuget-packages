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

## Latest list — 2026-12-22 14:20 UTC

New packages created between 2026-12-22 13:22 UTC and 2026-12-22 14:20 UTC.

[Full CSV](data/new-nuget-packages-2026-12-22T14-20-58-39128Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-22 13:25:14 | [Affine.Earth](https://www.nuget.org/packages/Affine.Earth) | 1.0.0 | Richard Gillespie, Affine.Ear… | Affine.Earth Zero-Float M8 = S4 x C4 VQbit and BigRat SDK with bit-frozen 168,9… |
| 2026-12-22 13:27:41 | [TabTabGo.WebStream.AMQP](https://www.nuget.org/packages/TabTabGo.WebStream.AMQP) | 8.0.0 | TabTabGo | Package Description |
| 2026-12-22 13:28:48 | [Novolis.Astro.Tool](https://www.nuget.org/packages/Novolis.Astro.Tool) | 2027.0.2.134 | Novolis | dotnet tool novolis-astro — stellar catalog inspection, cartography, route plan… |
| 2026-12-22 13:33:21 | [xyz.repoficialx.deneOS.dosu.System](https://www.nuget.org/packages/xyz.repoficialx.deneOS.dosu.System) | 0.5.1 | repoficialx | System configuration extension for dosu, deneOS System Utilities library for de… |
| 2026-12-22 13:33:46 | [xyz.repoficialx.deneOS.DPKCore](https://www.nuget.org/packages/xyz.repoficialx.deneOS.DPKCore) | 0.5.1 | repoficialx | deneOS Package format for deneOS app development |
| 2026-12-22 13:39:15 | [Lanthra.AspNetCore](https://www.nuget.org/packages/Lanthra.AspNetCore) | 0.1.2 | The Lanthra Authors | Lanthra for ASP.NET Core: see what broke in your app, fix it with your agent. O… |
| 2026-12-22 13:40:45 | [DPKCore](https://www.nuget.org/packages/DPKCore) | 0.5.1 | repoficialx | deneOS Package format for deneOS app development |
| 2026-12-22 13:41:26 | [dosu.AI](https://www.nuget.org/packages/dosu.AI) | 1.0.0 | dosu.AI | Package Description |
| 2026-12-22 13:41:41 | [dosu.UI](https://www.nuget.org/packages/dosu.UI) | 0.5.1 | repoficialx | User Interface extension for dosu, deneOS System Utilities library for deneOS a… |
| 2026-12-22 13:41:54 | [dosu](https://www.nuget.org/packages/dosu) | 0.5.1 | repoficialx | deneOS System Utilities library for deneOS app development |
| 2026-12-22 13:43:49 | [Pagemere](https://www.nuget.org/packages/Pagemere) | 1.0.0 | jaredalexanderhill | A PDF viewer component for Blazor (MAUI Hybrid, Server and WebAssembly): docume… |
| 2026-12-22 13:47:12 | [TechnicalUnits.Maui](https://www.nuget.org/packages/TechnicalUnits.Maui) | 1.5.0.356 | Thilo Viereck | TechnicalUnits is a library for SI units and engineering notation, supporting f… |
| 2026-12-22 13:55:38 | [dosu.System](https://www.nuget.org/packages/dosu.System) | 1.0.0 | dosu.System | Package Description |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
