## MySQL - MariaDB
### Versions
* MySQL 5.1 and later
* MariaDB 10.0 and later
### Drivers
* MySql.Data (Oracle)
### Limitations
* The DELIMITER keyword is not supported in the sql scripts.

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
