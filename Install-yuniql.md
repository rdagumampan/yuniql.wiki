## Install Yuniql CLI
### Install with Powershell
Downloads latest yuniql CLI and append into `PATH` environment variable.
```powershell
Invoke-WebRequest -Uri https://github.com/rdagumampan/yuniql/releases/download/latest/yuniql-cli-win-x64-latest.zip -OutFile  "c:\temp\yuniql-win-x64-latest.zip"
Expand-Archive "c:\temp\yuniql-win-x64-latest.zip" -DestinationPath "c:\temp\yuniql-cli"
$Env:Path += ";c:\temp\yuniql-cli"

yuniql version
```

### Install with Chocolatey
Downloads latest yuniql CLI with [Chocolatey](https://chocolatey.org/) package manager. See further instructions here https://chocolatey.org/install.
```console
choco install yuniql
yuniql version
```

### Install with .NET Core Global Tool
Installs latest yuniql CLI with .NET Core Global Tool. Requires .NET Core 3.0 SDK installed.
```console
dotnet tool install -g yuniql
yuniql version
```

### Download from source
Download zipped paclage containing `yuniql.exe` file and extract to your workspace directory.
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