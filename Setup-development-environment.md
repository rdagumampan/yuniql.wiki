Yuniql solution can be built from main solution file Yuniql.sln. When running platform tests, you need to set required environment variables first. The table describe the purpose of each directory.

|Solution/Directory|Description|
|---|---|
|Yuniql.sln|The main solution to build Yuniql CLI with default support for SqlServer. The unit tests and extensibility interfaces for building plugins are here.
|yuniql-extensibility|Interfaces to implement to support a database platform. Yuniql.SqlServer, Yuniql.PostgreSql, and Yuniql.MySql all implements the interface.|
|yuniql-core|Holds main execution engine for running database migrations.|
|yuniql-platforms|Specific DB platform implementation are placed here. Each directory is compiled as nuget package.|
|yuniql-tests|Contains unit tests and platform verification test projects.|
|yuniql-cli|When built, produces the compatible `yuniql.exe` file or publishes .DLLs for Linux clients.|

|Solution/Directory|Description|
|---|---|
|yuniql-aspnetcore|Produces Yuniql.AspNetCore nuget package for use in .NET Core WebApp, WebApi and Worker projects.|
|yuniql-distribution|Holds distribution of yuniql via Chocolatey or other distribution channels.|
|yuniql-azure-pipelines|Products packages for Azure DevOps Marketplace.|

#### Prerequisites
* [.NET Core 3.0 SDK](https://dotnet.microsoft.com/download/dotnet-core/3.0)
* [VS Code / Visual Studio 2019](https://code.visualstudio.com/download)
* [Docker Desktop](https://www.docker.com/products/docker-desktop), its much easier to run platform tests with containerized databases! :)

#### Building the code

```console
cd yuniql-cli
dotnet build
```

#### Publishing as self-contained application (win-x64)

```console
cd yuniql-cli
dotnet publish -c release -r win-x64 /p:publishsinglefile=true /p:publishtrimmed=true
```

#### Running platform tests

https://github.com/rdagumampan/yuniql/blob/master/yuniql-tests/platform-tests/README.md

## Found bugs?

Help us improve further please [create an issue](https://github.com/rdagumampan/yuniql/issues/new).