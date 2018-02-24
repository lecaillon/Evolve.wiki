Below is a list of all variables available to configure Evolve.

## App.config / Web.config
The variables must be declared in the \<appSettings\> section of your configuration file.

## Evolve.json
The evolve.json file must be placed in the project root folder next to the .csproj and copied to the outpup directory at build time.

### Different configurations for different uses
Sometimes `Evolve.ConnectionString` or `Evolve.Locations` must be different between all your environments.
Since version 1.4 you can specify multiple configuration files that will be merged at build-time depending on the selected `build configuration`.

Example with 2 configurations files **Evolve.json** and **Evolve.Staging.json** (assuming you've created a specific `build configuration` called `Staging`), the result will be:
- In **Debug** configuration mode, only the Evolve.json file is loaded by Evolve.
- In **Staging** configuration mode, the Evolve.json file will be loaded first and then, will be overridden by the Evolve.Staging.json file.

## Options

| Option | Required | Default | Description |
|-------------------------------|:--------:|:-----------:|-------------------------------------------------------------------|
| Evolve.ConnectionString | Yes |  | The connection string to the database (can also be the name of a key in a connectionStrings section of your config file). Must have the necessary privileges to execute ddl. |
| Evolve.Driver | Yes |  | One of the following supported drivers: <ul><li>Npgsql</li><li>Microsoft.Data.Sqlite</li><li>System.Data.SQLite</li><li>SqlClient (SQL Server)</li><li>MySql.Data</li></ul> |
| Evolve.Locations | Yes | Sql_Scripts | Paths (separated by semicolon) to scan recursively for migrations |
| Evolve.EraseDisabled | No |  | When true, ensures that Evolve will never erase schemas. **Highly recommended in production.** |
| Evolve.Command | No | | <ul><li>**migrate**: migrates the database</li><li>**erase**: erases the database schema(s) Evolve has created or has found it empty</li><li>**repair**: corrects checksums of applied migrations, with the ones from migration scripts</li></ul> **When empty Evolve does nothing.** |
| Evolve.EraseOnValidationError | No |  | When true, if validation phase fails, Evolve will erase the database schemas and will re-execute migration scripts from scratch. **Intended to be used in development only.** |
| Evolve.Encoding | Yes | UTF-8 | The encoding of SQL migration files. |
| Evolve.SqlMigrationPrefix | Yes | V | Migration file name prefix. |
| Evolve.SqlMigrationSeparator | Yes | __ | Migration file name separator. |
| Evolve.SqlMigrationSuffix | Yes | .sql | Migration file name suffix. |
| Evolve.Schemas | No |  | A semicolon separated list of schema managed by Evolve.  If empty, the default schema for the datasource connection is used. |
| Evolve.MetadataTableSchema | No |  | The schema containing the metadata table. If empty, the first schema defined in Schemas or the one of the datasource connection. |
| Evolve.MetadataTableName | Yes | changelog | The metadata table name. |
| Evolve.PlaceholderPrefix | Yes | ${ | The prefix of the placeholders. |
| Evolve.PlaceholderSuffix | Yes | } | The suffix of the placeholders. |
| Evolve.Placeholder. | No |  | Placeholders are strings prefixed by: "Evolve.Placeholder." to replace in sql migrations. |
| Evolve.TargetVersion | No |  | Target version to reach. If empty it evolves all the way up. |
| Evolve.StartVersion | No | 0 | Version used as starting point for already existing databases. If empty, start version = 0. |
| Evolve.EnableClusterMode  | No | true | When true, Evolve will use a session level lock to coordinate the migrations on multiple nodes. This prevents two distinct Evolve executions from executing an Evolve command on the same database at the same time. |
| Evolve.OutOfOrder | No | false | Allows migrations to be run "out of order". If you already have versions 1 and 3 applied, and now a version 2 is found, it will be applied too instead of being ignored. |
| Evolve.CommandTimeout | No |  | The time in seconds to wait for the migration to execute before terminating the command and generating an error. |
