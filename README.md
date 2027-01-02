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

## Latest list — 2027-01-02 05:19 UTC

New packages created between 2027-01-02 04:22 UTC and 2027-01-02 05:19 UTC.

[Full CSV](data/new-nuget-packages-2027-01-02T05-19-44-204173Z.csv)

| Created (UTC) | Package | Version | Authors | Description |
| :------------ | :------ | :------ | :------ | :---------- |
| 2027-01-02 04:35:47 | [nugetgo.github.com.dustin.go-humanize](https://www.nuget.org/packages/nugetgo.github.com.dustin.go-humanize) | 1.1.0 | go2cs conversion | unofficial go2cs C# conversion of github.com/dustin/go-humanize v1.1.0, built o… |
| 2027-01-02 04:36:13 | [nugetgo.github.com.Masterminds.semver.v3](https://www.nuget.org/packages/nugetgo.github.com.Masterminds.semver.v3) | 3.5.0 | go2cs conversion | unofficial go2cs C# conversion of github.com/Masterminds/semver/v3 v3.5.0, buil… |
| 2027-01-02 04:36:14 | [nugetgo.github.com.go-viper.mapstructure.v2](https://www.nuget.org/packages/nugetgo.github.com.go-viper.mapstructure.v2) | 2.6.0 | go2cs conversion | unofficial go2cs C# conversion of github.com/go-viper/mapstructure/v2 v2.6.0, b… |
| 2027-01-02 04:36:14 | [nugetgo.github.com.cespare.xxhash.v2](https://www.nuget.org/packages/nugetgo.github.com.cespare.xxhash.v2) | 2.3.0 | go2cs conversion | unofficial go2cs C# conversion of github.com/cespare/xxhash/v2 v2.3.0, built on… |
| 2027-01-02 04:36:15 | [nugetgo.github.com.go-chi.chi.v5](https://www.nuget.org/packages/nugetgo.github.com.go-chi.chi.v5) | 5.5.0 | go2cs conversion | unofficial go2cs C# conversion of github.com/go-chi/chi/v5 v5.5.0, built on the… |
| 2027-01-02 04:36:16 | [nugetgo.github.com.google.go-cmp](https://www.nuget.org/packages/nugetgo.github.com.google.go-cmp) | 0.7.0 | go2cs conversion | unofficial go2cs C# conversion of github.com/google/go-cmp v0.7.0, built on the… |
| 2027-01-02 04:36:16 | [nugetgo.github.com.robfig.cron.v3](https://www.nuget.org/packages/nugetgo.github.com.robfig.cron.v3) | 3.0.1 | go2cs conversion | unofficial go2cs C# conversion of github.com/robfig/cron/v3 v3.0.1, built on th… |
| 2027-01-02 04:36:17 | [nugetgo.github.com.hashicorp.golang-lru.v2](https://www.nuget.org/packages/nugetgo.github.com.hashicorp.golang-lru.v2) | 2.0.7 | go2cs conversion | unofficial go2cs C# conversion of github.com/hashicorp/golang-lru/v2 v2.0.7, bu… |
| 2027-01-02 04:36:18 | [nugetgo.github.com.hashicorp.go-version](https://www.nuget.org/packages/nugetgo.github.com.hashicorp.go-version) | 1.9.0 | go2cs conversion | unofficial go2cs C# conversion of github.com/hashicorp/go-version v1.9.0, built… |
| 2027-01-02 05:06:21 | [SafePath](https://www.nuget.org/packages/SafePath) | 1.0.0-rc1 | SafePath | Package Description |

## Data source

Data comes from the [nuget.org APIs](https://learn.microsoft.com/nuget/api/
overview), operated by the .NET Foundation. Package metadata is provided by
the package authors. This project is not affiliated with or endorsed by
Microsoft or the .NET Foundation.
