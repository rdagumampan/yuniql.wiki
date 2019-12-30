Run your database migration when your ASP.NET Core host service starts up. This ensures that database is always at latest compatible state before operating the service. This is made using `Yuniql.AspNetCore` nuget package. Package can be used for Worker and WebApp services. 

#### I. Pre-requisites
- .NET Core 3.0+ SDK
- SQL Server or Azure SQL Database

#### II. Prepare your database

Deploy an SQL Server on container or use your preferred instance.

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

3. Copy [this sample sqldb](https://github.com/rdagumampan/yuniql/releases/download/latest/sqlserver-sample.zip) project into root directory

![](https://github.com/rdagumampan/yuniql/blob/master/assets/wiki-sample-aspnetcore-01.png)

4. Modify the `Configure` method of `Startup.cs`, add these lines

	```csharp
	using Yuniql.AspNetCore;
	```
	
	```csharp
	var configuration = new YuniqlConfiguration
	{
		WorkspacePath = Path.Combine(Environment.CurrentDirectory, "_db"),
		ConnectionString = "Server=localhost,1400;Database=yuniqldb;User Id=SA;Password=P@ssw0rd!",
		AutoCreateDatabase = true
	};
	app.UseYuniql(configuration);

	//optional configuration for more advanced features
	//TargetVersion ="v1.00",
	//Tokens = new List<KeyValuePair<string, string>> {
	//    new KeyValuePair<string, string>("VwColumnPrefix1","Vw1"),
	//    new KeyValuePair<string, string>("VwColumnPrefix2","Vw2"),
	//    new KeyValuePair<string, string>("VwColumnPrefix3","Vw3"),
	//    new KeyValuePair<string, string>("VwColumnPrefix4","Vw4")
	//},
	//Delimiter = ",",
	//DebugTraceMode = true
	```

4. Test run

	```csharp
	dotnet build
	dotnet run --debug
	```

#### IV. Found bugs?

Help us improve further please [create an issue](https://github.com/rdagumampan/yuniql/issues/new).