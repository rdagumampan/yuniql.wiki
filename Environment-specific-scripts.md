*** FEATURE UNDER DEVELOPMENT

Some scripts may only be applicable in specific environment. For example,you may want to create big tables with partition functions and partition schemes in PRODUCTION but not in DEV and TEST environment. 

```console
yuniql run -a --environment DEVELOPMENT
yuniql run -a --environment TEST
yuniql run -a --environment STAGING
yuniql run -a --environment PRODUCTION
```

```console
v1.0
	- storedprocedures
	- views
	- tables
	- schemas
	- _dev
		- storedprocedures
		- views
		- tables
		- schemas
	- _test
		- storedprocedures
		- views
		- tables
		- schemas
	- _staging
		- storedprocedures
		- views
		- tables
		- schemas
	- _prod
		- storedprocedures
		- views
		- tables
		- schemas
```

### Found bugs?
Help us improve further please [create an issue](https://github.com/rdagumampan/yuniql/issues/new).