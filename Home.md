<img align="right" src="https://github.com/rdagumampan/yuniql/blob/master/assets/yuniql-logo.png" width="200"> **`yuniql`** is a schema versioning and database migration tool made for sql server. It follows a pure sql-based approach to manage schema evolution. This means all scripts are placed transparently as `.sql` files and versions are arranged as series of ordinary directories. Scripts are executed in the same order as they are listed by your OS.

### Why yuniql?
- Raw SQL+. Versions as normal directories, your scripts on series of plain old .sql files.. Take full control of your schema. 
- .NET Core Native. Released as self-contained .NET Core 3.0 application. Stand-alone .exe file, no need for .NET CLR or any runtime dependencies to be installed.
- Bulk import. Load up your master data and lookup tables from CSV files.
- DevOps friendly. Azure Pipeline Tasks available in Az DevOps Market Place.
- Docker ready. Base images to host your scripts and execute.
- Cross platform. Works with windows and major linux distros.
- Extensible. Execute custom built C# plugins for very special action. ***
- Open Source. Absolutely free for personal or commercial use. Released under Apache License version 2.0.

*** planned or being evaluated/developer/tested

---
### To start using **`yuniql`**

1. Clone sample project
	```bash
	git clone https://github.com/rdagumampan/yuniql c:\temp\yuniql
	cd c:\temp\yuniql\sqlserver-samples\visitph-db
	```

2. Download latest `yuniql` build<br>

	```bash
	powershell Invoke-WebRequest -Uri https://ci.appveyor.com/api/projects/rdagumampan/yuniql/artifacts/yuniql-latest-win-x64.zip -OutFile  "c:\temp\yuniql\yuniql-latest-win-x64.zip"
	powershell Expand-Archive "c:\temp\yuniql\yuniql-latest-win-x64.zip" -DestinationPath "c:\temp\yuniql\sqlserver-samples\visitph-db"
	```

	>`Expand-Archive` requires at least powershell v5.0+ running on your machine. You may also [download manually here](https://ci.appveyor.com/api/projects/rdagumampan/yuniql/artifacts/yuniql-latest-win-x64.zip) and extract to desired directory.

3. Set default connection string to target database<br>
	- Using an sql account<br>
	`Server=<server-instance>,[<port-number>];Database=VisitorDB;User Id=<sql-user-name>;Password=<sql-user-password>`	
	- Using trusted connection<br>
	`Server=<server-instance>,[<port-number>];Database=VisitorDB;Trusted_Connection=True;`<br><br>

	```bash
	SETX YUNIQL_CONNECTION_STRING "Server=.\;Database=VisitorDB;Trusted_Connection=True;"
	```

4. Run migration<br>
The following commands `yuniql` to discover the project directory, creates the target database if it doesn't exist and runs all migration steps in the order they are listed. These includes `.sql` files, directories, subdirectories, and csv files. Tokens are also replaced via `-k` parameters.
	```bash
	yuniql run -a -k "VwColumnPrefix1=Vw1,VwColumnPrefix2=Vw2,VwColumnPrefix3=Vw3,VwColumnPrefix4=Vw4"
	yuniql info

	Version         Created                         CreatedBy
	v0.00           2019-11-03T16:29:36.0130000     DESKTOP-ULR8GDO\rdagumampan
	v1.00           2019-11-03T16:29:36.0600000     DESKTOP-ULR8GDO\rdagumampan
	v1.01           2019-11-03T16:29:36.1130000     DESKTOP-ULR8GDO\rdagumampan
	```

5. Verify results<br>
Query tables with SSMS or your preferred SQL client
	```sql
	//SELECT * FROM [dbo].[Visitor]
	VisitorID   FirstName   LastName    Address  Email
	----------- ----------- ----------- ------------------------------------------
	1000        Jack        Poole       Manila   jack.poole@never-exists.com
	1001        Diana       Churchill   Makati   diana.churchill@never-exists.com
	1002        Rebecca     Lyman       Rizal    rebecca.lyman@never-exists.com
	1003        Sam         Macdonald   Batangas sam.macdonald@never-exists.com
	1004        Matt        Paige       Laguna   matt.paige@never-exists.com
	```
---	
### Found bugs?

Help us improve further please [create an issue](https://github.com/rdagumampan/yuniql/issues/new).
