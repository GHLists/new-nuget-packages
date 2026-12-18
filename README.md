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

## Latest list — 2026-12-18 05:20 UTC

New packages created between 2026-12-18 04:19 UTC and 2026-12-18 05:20 UTC.

[Full CSV](data/new-nuget-packages-2026-12-18T05-20-41-334234Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-18 04:25:57 | [com.EBS.Common.Application.Legacy](https://www.nuget.org/packages/com.EBS.Common.Application.Legacy) | 1.6.8.101 | EBS.Common.Application.Legacy | common application |
| 2026-12-18 04:34:21 | [Bitzsoft.Integrations.FileStorage.S3Compatible](https://www.nuget.org/packages/Bitzsoft.Integrations.FileStorage.S3Compatible) | 1.0.5 | Bitzsoft | S3 兼容对象存储实现 — 零 AWS SDK，基于 HttpClient 与 SigV4 签名 |
| 2026-12-18 04:47:54 | [CMyPDF.MuPDFSharp.Native](https://www.nuget.org/packages/CMyPDF.MuPDFSharp.Native) | 1.26.1 | MuPDF.NET contributors | Cross-platform .NET 8 bindings for MuPDF with bundled native libraries for Wind… |
| 2026-12-18 04:56:00 | [BagusErp.Data.MySql](https://www.nuget.org/packages/BagusErp.Data.MySql) | 1.2.0 | Gravicode Studios | MySQL and MariaDB provider for Bagus ERP. |
| 2026-12-18 05:09:44 | [Holos.Domain](https://www.nuget.org/packages/Holos.Domain) | 0.8.1 | Jesús Alejandro Molina Peñahe… | Contratos de dominio para ASP.NET Boilerplate: entidades con compañía, entradas… |
| 2026-12-18 05:09:45 | [Holos.Architecture](https://www.nuget.org/packages/Holos.Architecture) | 0.8.1 | Jesús Alejandro Molina Peñahe… | Guardas de arquitectura para proyectos de prueba: entidades con compañía sin Db… |
| 2026-12-18 05:09:45 | [Holos.Data](https://www.nuget.org/packages/Holos.Data) | 0.8.1 | Jesús Alejandro Molina Peñahe… | Seeds versionados y procesamiento por lotes en .NET. |
| 2026-12-18 05:09:46 | [Holos.EFCore](https://www.nuget.org/packages/Holos.EFCore) | 0.8.1 | Jesús Alejandro Molina Peñahe… | Seeds transaccionales y diagnóstico de comandos relacionales para EF Core. |
| 2026-12-18 05:09:46 | [Holos.PostgreSql](https://www.nuget.org/packages/Holos.PostgreSql) | 0.8.1 | Jesús Alejandro Molina Peñahe… | Cargas binarias para PostgreSQL con EF Core. |
| 2026-12-18 05:09:47 | [Holos.Mapping](https://www.nuget.org/packages/Holos.Mapping) | 0.8.1 | Jesús Alejandro Molina Peñahe… | Generador Rust de mapeos C# tipados y proyecciones LINQ. Requiere rustc al comp… |
| 2026-12-18 05:09:47 | [Holos.EntityFrameworkCore](https://www.nuget.org/packages/Holos.EntityFrameworkCore) | 0.8.1 | Jesús Alejandro Molina Peñahe… | Compañía activa implícita para ASP.NET Boilerplate (Abp.*): filtro global y asi… |
| 2026-12-18 05:09:48 | [Holos.Application](https://www.nuget.org/packages/Holos.Application) | 0.8.1 | Jesús Alejandro Molina Peñahe… | Clases base de servicios de aplicación para ASP.NET Boilerplate: CRUD con compa… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
