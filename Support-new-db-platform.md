## **** DEPRECATED CONTENT ###

YUNIQL works with SqlServer by default while all other RDBMS platforms like MySql and PostgreSql are available as plugins. YUNIQL detects plugins by reflecting through the DLLs inside the `.plugins` folder of the workspace or from the value of environment variable `YUNIQL_PLUGINS`. These are the steps to implement your own plugin:

## Prerequisites:
- .NET Core 3.0+ SDK
- VSCode / VS 2019

## Build your plugin
The following steps shows how support MySql plugin was built from a new dotnet class library and how to run the platform tests to target this plugin.

### Create new prject `Yuniql.<YourDataPlatformName>` ex `Yuniql.Snowflake`

1. Create a new project

	```console
	dotnet new classlib -o mysql
	```

2. Use `Yuniql.Extensibility`

	```console
	dotnet add package Yuniql.Extensibility
	```

3. Implement `IDataService` such as `Yuniql.Snowflake.SnowflakeDataService`

4. Implement `IBulkImportService` such as `Yuniql.Snowflake.SnowflakeBulkImportService`

5. Add some icons and attach LICENSE.md

6. Update `Yuniql.Core.SUPPORTED_DATABASES`

7. Update `Yuniql.CLI.MigrationServiceFactory`

8. Update `Yuniql.CLI.CommandLineService.cs` on `RunPlatformsOption` method

## Unit test your plugin

1. Create new test project

	```console
	dotnet new mstest -o unitests
	```

2. Use `Yuniql.Core`

	```console
	dotnet add package Yuniql.Core
	```

3. Test run

	```csharp
	[TestMethod]
	public void TestBasicRun()
	{
		//arrange
		//uses the samples project in the same directory as this test project
		var workspacePath = Path.Combine(Directory.GetParent(Directory.GetParent(Directory.GetParent(Directory.GetParent(Environment.CurrentDirectory).ToString()).ToString()).ToString()).ToString(), "samples");
		var connectionString = @$"Host=localhost;Port=5432;Username=app;Password=app;Database=yuniqldb_{Guid.NewGuid().ToString().Substring(0,4)}";

		var traceService = new ConsoleTraceService();
		var dataService = new MySqlDataService(traceService);
		dataService.Initialize(connectionString);

		var bulkImportService = new MySqlBulkImportService(traceService);
		bulkImportService.Initialize(connectionString);

		var testDataService = new MySqlTestDataService(dataService);

		//act
		var migrationService = new MigrationService(dataService, bulkImportService, traceService);
		migrationService.Run(workspacePath, null, true, tokenKeyPairs: null, verifyOnly: false);

		//assert
		testDataService.CheckIfDbExist(connectionString).ShouldBeTrue();
		testDataService.CheckIfDbObjectExist(connectionString, "company").ShouldBeTrue();
		testDataService.CheckIfDbObjectExist(connectionString, "company_view").ShouldBeTrue();
	}
	```

## Platform test your plugin

1. Prepare your database (pref with a container instance)
	
	```console
	docker run --name mysql -e MYSQL_ROOT_PASSWORD=app -d -p 3306:3306 mysql:latest --default-authentication-plugin=mysql_native_password
	```

2. Configure your connection string

	```console
	cd yuniql-plugins\mysql\src
	dotnet publish -c release -r win-x64 -o ".plugins\mysql"

	SETX YUNIQL_PLUGINS "C:\play\yuniql\yuniql-plugins\mysql\.plugins\mysql"
	SETX YUNIQL_TEST_TARGET_PLATFORM "mysql"
	SETX YUNIQL_TEST_CONNECTION_STRING "Server=localhost;Port=3306;Database=yuniqldb;Uid=root;Pwd=app;"
	```

3. Run the platform tests
	
	```console
	cd yuniql-platformtests
	dotnet build
	dotnet test -v n
	```

## Found bugs?

Help us improve further please [create an issue](https://github.com/rdagumampan/yuniql/issues/new).