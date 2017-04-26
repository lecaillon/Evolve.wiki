## MSBuild task / `dotnet build`
Evolve NuGet installation adds a new **post build MSBuild task** (*Evolve.targets*) to your project.
- Example for .NET project:
```xml
<UsingTask TaskName="Evolve.MsBuild.EvolveBoot" AssemblyFile="$(TargetDir)\Evolve.dll" />
<Target Name="SqlMigration" AfterTargets="Build">
  <EvolveBoot TargetPath="$(TargetPath)" ProjectDir="$(ProjectDir)" EvolveNugetPackageBuildDir="$(MSBuildThisFileDirectory)" IsDotNetStandardProject="false" />
</Target>
```

This task is automatically executed **after a successful build** and starts the Evolve [command](https://github.com/lecaillon/Evolve/wiki/Commands) defined in your configuration file ("migrate" if none).
If the command fails, the entire MSBuild process is stopped in error.

## In-App

You can also choose to launch Evolve directly from your code.
This way, if you pass your database connection and your logging strategy, the configuration file is no longer required.

```c#
var cnn = new NpgsqlConnection("Server=127.0.0.1;Port=5432;Database=my_database;User Id=postgres;Password=postgres;");
var evolve = new Evolve(cnn, msg => Console.WriteLine(msg))
{
    Locations = new List<string> { @"sql\migration", @"sql\dataset" },
    MustEraseOnValidationError = true,
    MetadataTableName = "DB_VERSION"
};

try
{
    evolve.Migrate();
}
catch
{
    ...
}
```
