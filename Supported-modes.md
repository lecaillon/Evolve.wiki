## MSBuild task
Evolve NuGet installation adds a new MSBuild task to your project (in your .csproj). 

```xml
<UsingTask TaskName="Evolve.MsBuild.EvolveBoot" AssemblyFile="$(TargetDir)\Evolve.dll" />
<Target Name="SqlMigration" AfterTargets="Build">
  <EvolveBoot TargetPath="$(TargetPath)" ProjectDir="$(ProjectDir)" />
</Target>
```

This task is automatically executed **after a successful build** and starts the Evolve [command](https://github.com/lecaillon/Evolve/wiki/Commands) defined in your configuration file ("migrate" if none).
If the command fails, the entire MSBuild process is stopped in error.

## In-App
