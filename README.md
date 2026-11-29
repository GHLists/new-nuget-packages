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

## Latest list — 2026-11-29 16:20 UTC

New packages created between 2026-11-29 15:21 UTC and 2026-11-29 16:20 UTC.

[Full CSV](data/new-nuget-packages-2026-11-29T16-20-15-832403Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-11-29 15:50:01 | [Fusi.Api.DataServices.PgSql](https://www.nuget.org/packages/Fusi.Api.DataServices.PgSql) | 0.2.0 | Daniele Fusi | PostgreSQL support for data services: a base seeder creating a database and imp… |
| 2026-11-29 15:50:12 | [NewLife.Imaging](https://www.nuget.org/packages/NewLife.Imaging) | 1.0.2026.1129-beta1… | 新生命开发团队 | Pure managed image codec, processing and drawing foundation library. 纯托管图像编解码、像… |
| 2026-11-29 16:04:07 | [CloudKosh](https://www.nuget.org/packages/CloudKosh) | 1.0.3 | CloudKosh | Package Description |
| 2026-11-29 16:08:07 | [MemQuery](https://www.nuget.org/packages/MemQuery) | 0.1.0 | Marlon Reis | Consultas fluentes em memória com semântica SQL (WHERE, JOIN, GROUP BY, janelas… |
| 2026-11-29 16:08:12 | [MemQuery.Csv](https://www.nuget.org/packages/MemQuery.Csv) | 0.1.0 | Marlon Reis | Entrada e saída CSV (RFC 4180) para o MemQuery, sem dependências: CsvQuery.From… |
| 2026-11-29 16:08:15 | [MemQuery.Extensions.DependencyInjection](https://www.nuget.org/packages/MemQuery.Extensions.DependencyInjection) | 0.1.0 | Marlon Reis | Registro do MemQuery na injeção de dependência: services.AddMemQuery(). |
| 2026-11-29 16:08:20 | [MemQuery.InPlace](https://www.nuget.org/packages/MemQuery.InPlace) | 0.1.0 | Marlon Reis | DML no lugar para o MemQuery: InsertInPlace, UpdateInPlace, DeleteInPlace, Upse… |
| 2026-11-29 16:08:23 | [MemQuery.Json](https://www.nuget.org/packages/MemQuery.Json) | 0.1.0 | Marlon Reis | Entrada por JSON e JSON Lines para o MemQuery com System.Text.Json: JsonQuery.F… |
| 2026-11-29 16:08:28 | [MemQuery.Xml](https://www.nuget.org/packages/MemQuery.Xml) | 0.1.0 | Marlon Reis | Entrada por XML para o MemQuery: Query.FromXml(xml).As<T>(). |
| 2026-11-29 16:08:52 | [CloudKoshCli](https://www.nuget.org/packages/CloudKoshCli) | 1.0.3 | CloudKoshCli | Package Description |
| 2026-11-29 16:10:01 | [XamlToolkit.WinUI.Markdown](https://www.nuget.org/packages/XamlToolkit.WinUI.Markdown) | 0.1.0-alpha | lgztx96 | WinUI Markdown controls with XAML and Direct2D renderers, implemented in Rust. |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
