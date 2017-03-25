## PostgreSQL
### Versions
* 9.0 and later
### Drivers
* Npgsql
### Limitations
Instructions that do not support being embedded in a transaction are not yet supported in migration scripts:
* CREATE INDEX CONCURRENTLY
* CREATE/DROP DATABASE
* COPY FROM STDIN
* VACUUM

## SQLite
### Versions
* SQLite3
### Drivers
* System.Data.SQLite
* Microsoft.Data.Sqlite

## SQL Server
### Versions
* 2008 and later
### Drivers
* SqlClient (ADO.NET)
### Limitations
* CREATE/DROP DATABASE
