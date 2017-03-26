## Migrate
```xml
<add key="Evolve.Command" value="migrate" />
```
Migrate is the main and default command of Evolve. Its goal: run the SQL scripts needed to keep your database up to date.
Its process is very simple.

At startup Evolve will collect all the migration scripts that are in the configured directories (_Evolve.Locations_) searching **recursively** for files with a specific [file name structure](https://github.com/lecaillon/Evolve/wiki/Commands#migration-file-structure).

All files are then sorted by version in ascending order regardless their initial directory. **Each version of a migration must be unique**, if not, the validation phase will fail.

A migration file is run only once. Once executed, the file name, its checksum (among athors) are saved in a metadata table in your database. This table is checked everytime Evolve is run, to see if the migration script has already been executed.

**Do not modify the content of a migration after its execution.** The checksum validation that Evolve executes before each migration would fail and you should then use the command repair or erase (in development) to fix it.

Each migration scripts is executed in a separate database transaction. Thus each script will either succeed or fail completely. Evolve will stop on the first error.

> Keep your migration files as small as possible. A lot of SQL scripts is not a problem.

### Migration file name structure
Example: V1.21.1.5__create_table_test.sql
- **prefix**: configurable, default: **V**
- **version**: numbers separated by a dot or one underscore. 1 or 1.0 or 1_0 or 01_1_2_3_4 are valid versions.
- **separator**: configurable, default: **__** (two underscores)
- **description**: words separated by underscores
- **suffix**: configurable, default: **.sql** 

> The first numbers that make up the version of your migration may be the release version of your application followed by a counter.

### Placeholders

Placeholders are strings prefixed by: *Evolve.Placeholder.* that will be replaced in sql migrations before their execution. They make it possible to get dynamic migrations depending on the environment.
```xml
<add key="Evolve.Placeholder.schema1" value="my_schema" />
<add key="Evolve.Placeholder.database" value="my_db" />
```
```sql
SELECT * FROM ${database}.${schema1}.TABLE_1; -- SELECT * FROM my_db.my_schema.TABLE_1;
```
## Erase
```xml
<add key="Evolve.Command" value="erase" />
```
Erases all the database objects (tables, views...) of the schemas created by Evolve or found empty. Otherwise Evolve will not do anything.
**This command is intended to be use in development** to start with a new clean database.

In production to prevent any unpleasant surprises set the option Evolve.EraseDisabled = true.

## Repair
```xml
<add key="Evolve.Command" value="repair" />
```
Repair is a command that corrects the checksums of applied migrations stored in the metadata table with those of the migration script files.