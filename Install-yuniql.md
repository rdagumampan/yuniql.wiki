### Install with powershell

```console
powershell Invoke-WebRequest -Uri https://github.com/rdagumampan/yuniql/releases/download/latest/yuniql-cli-win-x64-latest-full.zip -OutFile  "c:\temp\yuniql-win-x64-latest.zip"
powershell Expand-Archive "c:\temp\yuniql-win-x64-latest.zip" -DestinationPath "c:\temp\yuniql-cli"
$Env:Path += ";c:\temp\yuniql-cli"
```

### Install on ASP.NET Core project

```console
dotnet add package Yuniql.AspNetCore
```

### Install on .NET Core project

```console
dotnet add package Yuniql.Core
```

### Install with dotnet 3.+ global tool

```console
dotnet tool install --global yuniql
```

### Install with choco

```console
choco install yuniql
```

### Found bugs?
Help us improve further please [create an issue](https://github.com/rdagumampan/yuniql/issues/new).