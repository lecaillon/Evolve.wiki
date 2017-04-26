Database migration tool for .NET and .NET Core. Inspired by [Flyway](https://flywaydb.org/).

## Overview

Evolve is an easy migration tool that uses plain old sql scripts. Its purpose is to automate your database changes, and help keep those changes synchronized through all your environments and developpement teams.

To do so, Evolve offers 3 commands:
- [migrate](https://github.com/lecaillon/Evolve/wiki/Commands#migrate)
- [erase](https://github.com/lecaillon/Evolve/wiki/Commands#erase)
- [repair](https://github.com/lecaillon/Evolve/wiki/Commands#repair)

## Configuration
- [x] [app.config / web.config](https://github.com/lecaillon/Evolve/wiki/Configuration)
- [x] [evolve.json](https://github.com/lecaillon/Evolve/wiki/Configuration)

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
- [x] [.NET Core CLI tools](https://github.com/lecaillon/Evolve/wiki/Supported-modes#msbuild-task) (`dotnet build`)

## Supported Frameworks
- [x] .NET 3.5+
- [x] .NET 4.5.1+
- [x] .NET Core 1.0+
