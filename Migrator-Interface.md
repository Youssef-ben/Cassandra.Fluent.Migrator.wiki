# Migrator Interface

Name: `IMigrator`

Represents the `interface` to be used by the user migrations. all the migrations should implement this interface and use it to register the classes to the `Dependency Injection`.

```CSharp
/// <summary>
/// Name of the current migration.
/// </summary>
string Name { get; set; }

/// <summary>
/// Version of the current migration.
/// </summary>
Version Version { get; set; }

/// <summary>
/// Description of the current migration (Optional).
/// </summary>
string Description { get; set; }

/// <summary>
/// This method will be used by the `CassandraMigrator` to execute the migration.
/// </summary>
ApplyMigration();
```