For now the .config is the only file format supported. A separated json configuration file for .NET Core projects will be available soon.

## App.config / Web.config
Below is a list of variables to declare when needed in the \<appSettings\> section of your configuration file.

## Evolve.json
Coming soon...

## Options

| Option | Required | Default | Description |
|-------------------------------|:--------:|:-----------:|-------------------------------------------------------------------|
| Evolve.ConnectionString | Yes |  | The connection string to the database (can also be the name of a key in a connectionStrings section of your config file). Must have the necessary privileges to execute ddl. |
| Evolve.Driver | Yes |  | One of the following supported drivers: <ul><li>Npgsql</li><li>Microsoft.Data.Sqlite</li><li>System.Data.SQLite</li><li>SqlClient (SQL Server)</li></ul> |
| Evolve.Locations | Yes | Sql_Scripts | Paths (separated by semicolon) to scan recursively for migrations |
| Evolve.EraseDisabled | No |  | When true, ensures that Evolve will never erase schemas. **Highly recommended in production.** |
| Evolve.Command | Yes | migrate | <ul><li>**migrate**: migrates the database</li><li>**erase**: erases the database schema(s) Evolve has created or has found it empty</li><li>**repair**: corrects checksums of applied migrations, with the ones from migration scripts</li></ul> |
| Evolve.EraseOnValidationError | No |  | When true, if validation phase fails, Evolve will erase the database schemas and will re-execute migration scripts from scratch. **Intended to be used in development only.** |
| Evolve.Encoding | Yes | UTF-8 | The encoding of SQL migration files. |
| Evolve.SqlMigrationPrefix | Yes | V | Migration file name prefix. |
| Evolve.SqlMigrationSeparator | Yes | __ | Migration file name separator. |
| Evolve.SqlMigrationSuffix | Yes | .sql | Migration file name suffix. |
| Evolve.Schemas | No |  |  |
| Evolve.MetadaTableSchema | No |  |  |
| Evolve.MetadaTableName | Yes | changelog |  |
| Evolve.PlaceholderPrefix | Yes | ${ |  |
| Evolve.PlaceholderSuffix | Yes | } |  |
| Evolve.TargetVersion | No |  |  |
| Evolve.Placeholder. | No |  |  |