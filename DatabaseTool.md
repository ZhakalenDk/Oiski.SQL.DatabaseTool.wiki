```cs
namespace Oiski.SQL.DatabaseTool
```
```cs
public sealed class DatabaseTool
```

### Properties
Access | Type | Name | Description
---|---|---|---|
public | string | DBName | The name of the database
public | string | PathToDatabase | The path to the database MDF file without the file itself.
public | string | ConnectionString | The connection string used to connect to the database

### Methods
Access | Return Type | Definition | Description |
---|---|---|---|
public | bool | Exists() | Checks if the MDF file exists and if it does it will set the internal `SqlConnection` using the `ConnectionString`
public | bool | CreateDatabase() | Creates an entirely new database, if it does not already exist. (_This will generate and MDF file and a LOG file at the specified `PathToDatabase`_)
public | bool | AssembleDatabase() | This will assemble tables for the database specified by the `ConnectionString`. This is done by executing the **query** found in the following file: `Quries\AssembleQuery.txt`
public | bool | CreateProcedures() | This will create stored procedures for the database specified by the `ConnectionString`. This is done by executing the **query** found in the following file: `Quries\ProcedureQuery.txt`
public | bool | PopulateDatabase() | This will populate the database specified by the `ConnectionString` with test data. This is done by executing the **query** found in the following file: `Quries\Populate.txt`
public | bool | DeleteData() | This will delete all data including tables and procedures for the database specified by the `ConnectionString`. This is done by executing the **query** found in the following file: `Quries\DeletionQuery.txt`
public | bool | DeleteDatabase(bool) | This will delete the entire database, which includes the Master Database File (MDF) and the reference in the LocalDB. The parsed boolean `value` defines whether or not to delete the log file associated with the database
public | [DatabaseTool](https://github.com/ZhakalenDk/Oiski.SQL.DatabaseTool/wiki/DatabaseTool) | DatabaseTool(string) | This will initialize a new instance of the [DatabaseTool](https://github.com/ZhakalenDk/Oiski.SQL.DatabaseTool/wiki/DatabaseTool) where the name of the database is set. The path where the database will be stored will be set according to `Path.GetDirectoryName(string)` based on the location of `Assembly.GetExecutingAssembly`.
public | [DatabaseTool](https://github.com/ZhakalenDk/Oiski.SQL.DatabaseTool/wiki/DatabaseTool) | DatabaseTool(string, string) | This will initialize a new instance of the [DatabaseTool](https://github.com/ZhakalenDk/Oiski.SQL.DatabaseTool/wiki/DatabaseTool) where the name and path for the database is set. The path to the database MDF file must be parsed without the filename itself

### Code Example
Coming Soon...