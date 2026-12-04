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

## Latest list — 2026-12-04 09:21 UTC

New packages created between 2026-12-04 08:19 UTC and 2026-12-04 09:21 UTC.

[Full CSV](data/new-nuget-packages-2026-12-04T09-21-35-865895Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-04 08:33:01 | [Nobita.Extensions.Logging.MySql](https://www.nuget.org/packages/Nobita.Extensions.Logging.MySql) | 4.1.0 | Nobita | Package Description |
| 2026-12-04 08:43:19 | [MicroUnit](https://www.nuget.org/packages/MicroUnit) | 0.1.0 | hsnmtw | A small, fast unit testing framework for .NET: tests listed by name (no reflect… |
| 2026-12-04 08:47:41 | [Ansight.Tools.Avalonia](https://www.nuget.org/packages/Ansight.Tools.Avalonia) | 1.11.1 | Ansight AI | Avalonia logical and visual tree, interaction, property, layout and rendering i… |
| 2026-12-04 08:47:44 | [Ansight.Avalonia](https://www.nuget.org/packages/Ansight.Avalonia) | 1.11.1 | Ansight AI | Ansight runtime, remote tools, logical and visual tree capture, and rendering i… |
| 2026-12-04 08:48:46 | [ActualLab.Fusion.Mesh](https://www.nuget.org/packages/ActualLab.Fusion.Mesh) | 16.1.30 | Actual Chat, Inc. | Mesh membership, sharding and RPC routing abstractions for ActualLab.Fusion: no… |
| 2026-12-04 09:05:08 | [DotFoundry.Sdk](https://www.nuget.org/packages/DotFoundry.Sdk) | 0.1.0 | DotFoundry contributors | Lo único que referencia una extensión: atributos, clases base y contratos del f… |
| 2026-12-04 09:05:13 | [DotFoundry.Metadata](https://www.nuget.org/packages/DotFoundry.Metadata) | 0.1.0 | DotFoundry contributors | Compila los atributos de los ensamblados en un MetadataModel inmutable y valida… |
| 2026-12-04 09:05:16 | [DotFoundry.Data](https://www.nuget.org/packages/DotFoundry.Data) | 0.1.0 | DotFoundry contributors | EF Core sobre PostgreSQL: modelo dinámico desde los metadatos, sincronización d… |
| 2026-12-04 09:05:17 | [DotFoundry.ControlPlane](https://www.nuget.org/packages/DotFoundry.ControlPlane) | 0.1.0 | DotFoundry contributors | Las tablas del plano de control de la plataforma: clientes y sus entornos (Prod… |
| 2026-12-04 09:05:26 | [DotFoundry.Runtime](https://www.nuget.org/packages/DotFoundry.Runtime) | 0.1.0 | DotFoundry contributors | El runtime de la plataforma: registro de la plataforma, sesión, herramientas de… |
| 2026-12-04 09:05:33 | [DotFoundry.Security](https://www.nuget.org/packages/DotFoundry.Security) | 0.1.0 | DotFoundry contributors | Autenticación propia (Identity sobre PostgreSQL), servidor de tokens OpenIddict… |
| 2026-12-04 09:05:36 | [DotFoundry.Testing](https://www.nuget.org/packages/DotFoundry.Testing) | 0.1.0 | DotFoundry contributors | Kit de pruebas para extensiones de DotFoundry: entorno con PostgreSQL desechabl… |
| 2026-12-04 09:05:43 | [DotFoundry.Templates](https://www.nuget.org/packages/DotFoundry.Templates) | 0.1.0 | DotFoundry contributors | Plantilla de proyecto de extensión de DotFoundry: una tabla, su lista y su fich… |
| 2026-12-04 09:05:52 | [DotFoundry.Tool](https://www.nuget.org/packages/DotFoundry.Tool) | 0.1.0 | DotFoundry contributors | Herramienta del SDK: asistente que crea una extensión de DotFoundry preguntando… |
| 2026-12-04 09:06:01 | [DotFoundry.Translations](https://www.nuget.org/packages/DotFoundry.Translations) | 0.1.0 | DotFoundry contributors | Herramienta del SDK: genera y comprueba los ficheros de traducción (Translation… |
| 2026-12-04 09:12:58 | [JamsrPay](https://www.nuget.org/packages/JamsrPay) | 0.1.0 | JamsrPay | Official zero-dependency .NET SDK for the JamsrPay cryptocurrency payment gatew… |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
