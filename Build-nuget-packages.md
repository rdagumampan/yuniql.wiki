### Build and publish all `nuget` packages
```console
build-nupkgs.bat
```

### Build and publish `Yuniql.Extensibility`
```console
dotnet pack ./yuniql-extensibility/Yuniql.Extensibility.csproj -p:packageversion=0.2.0 -c release -o nupkgs
dotnet nuget push ./nupkgs/Yuniql.Extensibility.0.2.0.nupkg -k APIKEY -s https://api.nuget.org/v3/index.json
```
### Build and publish `Yuniql.Core`
```console
dotnet pack ./yuniql-core/Yuniql.Core.csproj -p:packageversion=0.2.0 -c release -o nupkgs
dotnet nuget push ./nupkgs/Yuniql.Core.0.2.0.nupkg -k APIKEY -s https://api.nuget.org/v3/index.json
```
### Build and publish `Yuniql.SqlServer`
```console
dotnet pack ./yuniql-sqlserver/Yuniql.SqlServer.csproj -p:packageversion=0.2.0 -c release -o nupkgs
dotnet nuget push ./nupkgs/Yuniql.SqlServer.0.2.0.nupkg -k APIKEY -s https://api.nuget.org/v3/index.json
```
### Build and publish `Yuniql.PostgreSql`
```console
dotnet pack ./yuniql-plugins/postgresql/src/Yuniql.PostgreSql.csproj -p:packageversion=0.2.0 -c release -o nupkgs
dotnet nuget push ./nupkgs/Yuniql.PostgreSql.0.2.0.nupkg -k APIKEY -s https://api.nuget.org/v3/index.json
```

### Build and publish `Yuniql.MySql`
```console
dotnet pack ./src/Yuniql.MySql.csproj -p:packageversion=$version -c release -o nupkgs
dotnet nuget push ./nupkgs/Yuniql.MySql.$version.nupkg -k $apiKey -s https://api.nuget.org/v3/index.json
```

### Found bugs?

Help us improve further please [create an issue](https://github.com/rdagumampan/yuniql/issues/new).