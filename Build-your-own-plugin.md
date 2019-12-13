YUNIQL works with SqlServer by default while all other RDBMS platforms like MySql and PostgreSql are available as plugins. YUNIQL detects plugins by reflecting through the DLLs inside the `.plugins` folder of the workspace or from the value of environment variable `YUNIQL_PLUGINS`. These are the steps to implement your own plugin:

#### Prerequisites:
- .NET Core 3.0+ SDK
- VSCode / VS 2019

#### Build your plugin

1. Create a new project

```console
dotnet new classlib -o sqllite
```

2. Use `Yuniql.Extensibility`

```
dotnet add package Yuniql.Extensibility
```

3. Implement `IDataService`

4. Implement `IBulkImportService`

5. Implement `ITestDataService`

#### Unit test your plugin

1. Create new test project

```console
dotnet new mstest -o unitests
```

2. Use `Yuniql.Core`

```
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

#### Platform test your plugin

1. Prepare your database (pref with a container instance)
	
	```console
	docker run --name postgresql -e POSTGRES_USER=app -e POSTGRES_PASSWORD=app -e POSTGRES_DB=yuniqldb  -d -p 5432:5432 postgres
	```

2. Configure your connection string

	```bash
	cd yuniql-plugins\mysql\src
	dotnet publish -c release -r win-x64

	SETX YUNIQL_PLUGINS "C:\play\yuniql\yuniql-plugins\mysql\src\bin\Release\netcoreapp3.0\win-x64\publish"
	SETX YUNIQL_TEST_TARGET_PLATFORM "mysql"
	SETX YUNIQL_TEST_CONNECTION_STRING "Server=localhost;Port=3306;Database=yuniqldb;Uid=root;Pwd=app;"
	```

3. Run the platform tests
	
	```console
	cd yuniql-platformtests
	dotnet build
	dotnet test -v n
	```


#### Found bugs?

Help us improve further please [create an issue](https://github.com/rdagumampan/yuniql/issues/new).