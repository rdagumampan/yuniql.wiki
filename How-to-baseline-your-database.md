There are two industry approach to versioning your database. These are *Database-first* and *Code-first*. Arguments on either are valid and we have great literature online on [this debate](https://www.google.com/search?q=database+first+vs+code+first). This is article is based on assumption that you preferred to do *Database-first* strategy.

### Baselining Strategies
Versioning your database begins with a Baseline. A Baseline version, is the `v0.00` of your database schema and master data. A baseline version helps create full visibility of your schema evolution. We identified three approaches to baselining databases:
1. Visual model first
2. Sql script first
3. `yuniqlx baseline`

#### Strategy 1: Visual model-first
Typically, we don't start our databases by hand-writing sql scripts, instead we use visual modelling tools such as SSMS, SSDT, IDERA, Sparx EA and similar tools. Especially for larger DW and RDBMS projects, the scripts comes last as a result of good-enough ER model. The scripts are then generated from the tool and this would make a sufficient starting point for baselining the db schema.

In this approach, you can generate all scripts from tool and place all scripts and directories inside `v0.00`. yuniql will discover and execute scripts in all directories and subdirectories.

```bash
yuniql init
cd v0.00
dir /O:N

10/21/2019  22:41    <DIR>          tables
10/21/2019  22:41    <DIR>          functions
10/21/2019  22:41    <DIR>          stored-procedures
10/21/2019  22:41    <DIR>          views
```

#### Strategy 2: SqlScript-first
For smaller databases especially those attached to microservices, the model is relatively small and tables can be scripted on the go. Its simple and you can manually place all your scripts in order in `v0.00`. Scripts are executed in order by file name.

```bash
yuniql init
cd v0.00
dir /O:N

10/21/2019  22:41                   01-setup-tables.sql
10/21/2019  22:41                   02-setup-stored-procedures.sql
10/21/2019  22:41                   03-initialize-tables.sql
```

#### Strategy 3: Use `yuniqlx baseline`

`yuniqlx baseline` is an experimental feature where we automate the script-generation of primary database objects and place results in `v0.00` of your migration project.  A command flow would look like this:

1. [Download latest `yuniqlx` build here](https://ci.appveyor.com/api/buildjobs/fqmphdr60lamkqvx/artifacts/yuniqlx-nightly.zip)
2. Setup your local workspace

	```bash
	yuniql init
	```

3. Baseline your db

	```bash
	yuniqlx baseline -c <your-source-database-connection-string> -p <your-v0.00-directory-path>
	```

4. Run your migration

	```bash
	yuniql run -c <your-source-database-connection-string> -a
	```

>NOTE: `yuniqlx` is an experimental feature and released as separate package. Because it's not everyday that we do baseline plus its heavy references to Sql Server SMO, I don't want to make this part of every release.

#### Strategy X: Use your preferred way

The are certainly other ways to baseline your database. As long as they they can be validated in your target database, it can be organized in `v0.00` of your yuniql project and they will be discovered and executed. 

#### Found bugs?

Help us improve further please [create an issue](https://github.com/rdagumampan/yuniql/issues/new).