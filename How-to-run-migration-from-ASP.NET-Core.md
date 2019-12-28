Yuniql on ASP.NET Core allows you to run database migration when the service starts up. This ensures that database is always at latest compatible state before performing operations.

#### I. Pre-requisites
- .NET Core 3.0+ SDK
- SQL Server or Azure SQL Database

#### II. Prepare your database

Deploy a sqlserver on container or use your preferred instance.

```console
docker run -e "ACCEPT_EULA=Y" -e "MSSQL_SA_PASSWORD=P@ssw0rd!" -p 1400:1433 -d mcr.microsoft.com/mssql/server:2017-latest
```

#### III. Run migration from web app

1. Create new web app

	```csharp
	dotnet --version
	3.0.100

	dotnet new web -o aspnetcore-sample
	cd aspnetcore-sample
	```

2. Add `Yuniql.AspNetCore`

	```csharp
	dotnet add package Yuniql.AspNetCore
	dotnet build
	```

3. Copy this sample sqldb project into root directory

![](https://github.com/rdagumampan/yuniql/blob/master/assets/wiki-sample-aspnetcore-01.png)

4. Add codes to `Configure` method of `Startup.cs`

	```csharp
	using Yuniql.AspNetCore;
	using System.IO;
	```
	
	```csharp
	var configuration = new YuniqlConfiguration
	{
		WorkspacePath = Path.Combine(Environment.CurrentDirectory, "_db"),
		ConnectionString = "Server=localhost,1400;Database=yuniqldb;User Id=SA;Password=P@ssw0rd!",
		AutoCreateDatabase = true
	};
	app.UseYuniql(configuration);
	```

4. Test run

	```csharp
	dotnet build
	dotnet run --debug
	```

#### IV. Found bugs?

Help us improve further please [create an issue](https://github.com/rdagumampan/yuniql/issues/new).