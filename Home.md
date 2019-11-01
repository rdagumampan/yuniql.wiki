<img align="right" src="https://github.com/rdagumampan/yuniql/blob/master/assets/yuniql-logo.png" width="200"> `yuniql` is a schema versioning and database migration tool for sql server. It follows the pure sql-based approach to manage schema evolution. This means all scripts are placed transparently as `.sql` files and versions are arranged as series of ordinary directories. Scripts are executed in the same order as they are list by your OS.

#### Why yuniql?
- Pure sql. All scripts are stored raw `.sql` files, no magic. 
- Bulk import. Load up your master data and lookup tables from CSV files.
- Cross platform. Works with windows and major linux distros. ***
- Devops pipelines ready. Agent tasks available in Az DevOps Market Place. ***
- Docker container ready. Base images to host your scripts and execute.
- Extensible. Excute custom built C# plugins for very special action. ***

*** planned or being evaluated/developer/tested