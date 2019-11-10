### Requirements
* .NET Core 3.0 SDK
* VS Code / Visual Studio 2019
* Docker

### Building the solution

```console
cd src
dotnet build
```

### Publish as self-contained application (win-x64)

```console
cd src
dotnet publish -c release -r win-x64 /p:publishsinglefile=true /p:publishtrimmed=true
```

### Publish as self-contained application (linux-x64)

```console
cd src
dotnet publish -c release -r linux-x64 /p:publishsinglefile=true /p:publishtrimmed=true
```
### Running tests

```console
cd tests
dotnet build
dotnet test
```

### Found bugs?

Help us improve further please [create an issue](https://github.com/rdagumampan/yuniql/issues/new).