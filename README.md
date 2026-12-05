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

## Latest list — 2026-12-05 07:19 UTC

New packages created between 2026-12-05 06:21 UTC and 2026-12-05 07:19 UTC.

[Full CSV](data/new-nuget-packages-2026-12-05T07-19-34-688878Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2026-12-05 06:33:12 | [ghul.testing](https://www.nuget.org/packages/ghul.testing) | 0.7.0 | degory | The test runner for ghūl programs: finds the tests marked @test(), runs them, a… |
| 2026-12-05 06:54:36 | [Compze.Sql.MicrosoftSql.Testing](https://www.nuget.org/packages/Compze.Sql.MicrosoftSql.Testing) | 0.1.0-alpha | Lidbom Solutions AB | Test databases from a DbPool for Compze's named SQL Server domain databases: Ms… |
| 2026-12-05 06:54:50 | [Compze.Sql.MySql.Testing](https://www.nuget.org/packages/Compze.Sql.MySql.Testing) | 0.1.0-alpha | Lidbom Solutions AB | Test databases from a DbPool for Compze's named MySQL domain databases: MySqlTe… |
| 2026-12-05 06:55:04 | [Compze.Sql.PostgreSql.Testing](https://www.nuget.org/packages/Compze.Sql.PostgreSql.Testing) | 0.1.0-alpha | Lidbom Solutions AB | Test databases from a DbPool for Compze's named PostgreSQL domain databases: Pg… |
| 2026-12-05 06:55:17 | [Compze.Sql.Sqlite.Testing](https://www.nuget.org/packages/Compze.Sql.Sqlite.Testing) | 0.1.0-alpha | Lidbom Solutions AB | Test databases from a DbPool for Compze's named SQLite domain databases: Sqlite… |
| 2026-12-05 06:55:24 | [Compze.Sql.Testing](https://www.nuget.org/packages/Compze.Sql.Testing) | 0.1.0-alpha | Lidbom Solutions AB | What Compze's SQL testing packages share: TestDatabaseSchemas, which says who s… |
| 2026-12-05 07:06:40 | [WpfToAvalonia.Xaml](https://www.nuget.org/packages/WpfToAvalonia.Xaml) | 0.1.0 | jzx | 将 WPF XAML 自动转换为 Avalonia XAML 的源生成器 + MSBuild 集成包 |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
