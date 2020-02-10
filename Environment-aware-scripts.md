Environment-aware scripts are `sql` files that targets specific environment. For example,you may want to create big tables in Production with dedicated SQL Server file group, applies partition functions and partition schemes, customized index fill factor but you don't need this in Development and Test environments. Another example is applying permissions by script that's different in Non-Production and Production environments.

## Prepare your repository
```console
v1.0
	- storedprocedures
	- views
	- tables
	- schemas
	- _development
		- tables
	- _test
		- tables
	- _staging
		- tables
	- _production
		- tables
```

## Run migrations

```console
yuniql run -a --environment DEVELOPMENT
yuniql run -a --environment TEST
yuniql run -a --environment STAGING
yuniql run -a --environment PRODUCTION
```

### Found bugs?
Help us improve further please [create an issue](https://github.com/rdagumampan/yuniql/issues/new).