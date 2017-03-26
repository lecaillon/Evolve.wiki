Database migration tool for .NET. Inspired by [Flyway](https://flywaydb.org/).

## Overview

Evolve is an easy migration tool that uses plain old sql scripts. Its purpose is to automate your database changes, and help keep those changes synchronized through all your environments and developpement teams.

Its process is very simple. A migration file is run only once. Once executed, the file name is saved in a _metadata_ table in your database. This table is checked everytime Evolve is run, to see if the migration script has already been executed.

Each migration scripts is executed in a separate database transaction. Thus each script will either succeed or fail completely. Evolve will stop on the first error.

## Supported Databases
- [x] PostgreSQL
- [x] SQLite
- [x] SQL Server
- [ ] MySQL / MariaDB
- [ ] Oracle support (for .NET Framework only)

Please refer to the [database documentation](https://github.com/lecaillon/Evolve/wiki/Supported-databases) for some helpful information on **drivers** and **compatibility**.

## Supported Modes
- [x] [MSBuild](https://github.com/lecaillon/Evolve/wiki/Supported-modes#msbuild-task)
- [x] [In-app](https://github.com/lecaillon/Evolve/wiki/Supported-modes#in-app)
- [ ] Evolve CLI tool

## Configuration
- [x] [app.config / web.config](https://github.com/lecaillon/Evolve/wiki/Configuration)
- [ ] [evolve.json](https://github.com/lecaillon/Evolve/wiki/Configuration)
