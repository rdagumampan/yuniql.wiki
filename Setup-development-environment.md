### Requirements
* [.NET Core 3.0 SDK](https://dotnet.microsoft.com/download/dotnet-core/3.0)
* [VS Code / Visual Studio 2019](https://code.visualstudio.com/download)
* [Docker Desktop](https://www.docker.com/products/docker-desktop)

## Building the solution

```console
cd yuniql-cli
dotnet build
```

## Publish as self-contained application (win-x64)

```console
cd yuniql-cli
dotnet publish -c release -r win-x64 /p:publishsinglefile=true /p:publishtrimmed=true
```

## Publish as self-contained application (linux-x64)

```console
cd yuniql-cli
dotnet publish -c release -r linux-x64 /p:publishsinglefile=true /p:publishtrimmed=true
```
## Running tests

```console
cd yuniql-tests
dotnet build
dotnet test
```

## Running with sql-server on container
The following commands deploys a stack of two containers; `db` and `test`. It creates an SQL Server - Developer Edition on a linux container and creates a test container to run yuniql integration tests.

```console
docker-compose down
docker-compose build --no-cache
docker-compose up
```

## Found bugs?

Help us improve further please [create an issue](https://github.com/rdagumampan/yuniql/issues/new).