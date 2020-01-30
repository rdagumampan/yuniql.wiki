## Install Yuniql CLI
### Install with Powershell
```powershell
Invoke-WebRequest -Uri https://github.com/rdagumampan/yuniql/releases/download/latest/yuniql-cli-win-x64-latest.zip -OutFile  "c:\temp\yuniql-win-x64-latest.zip"
Expand-Archive "c:\temp\yuniql-win-x64-latest.zip" -DestinationPath "c:\temp\yuniql-cli"
$Env:Path += ";c:\temp\yuniql-cli"

yuniql version
```

### Install with Chocolatey
```console
choco install yuniql
yuniql version
```

### Install with .NET Core Global Tool
```console
dotnet tool install -g yuniql
yuniql version
```

### Download direct from source<br>
https://github.com/rdagumampan/yuniql/releases/download/latest/yuniql-cli-win-x64-latest.zip

## Install Nuget Package
### Install on ASP.NET Core project
```console
dotnet add package Yuniql.AspNetCore
```

### Install on .NET Core project
```console
dotnet add package Yuniql.Core
```

### Found bugs?
Help us improve further please [create an issue](https://github.com/rdagumampan/yuniql/issues/new).