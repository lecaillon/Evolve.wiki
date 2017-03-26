## Migrate
```xml
<add key="Evolve.Command" value="migrate" />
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