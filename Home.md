<img align="right" src="https://github.com/rdagumampan/yuniql/blob/master/yuniql-logo.png"> `yuniql` is a schema versioning and database migration tool for sql server. It follows the pure sql-based approach to manage schema evolution. This means all scripts are placed transparently as `.sql` files and versions are arranged as series of ordinary directories. Scripts are executed in the same order as they are list by your OS. The most typical work flow would be:
- `yuniql init`
- `yuniql vnext`
- `yuniql run`
- `yuniql info`
