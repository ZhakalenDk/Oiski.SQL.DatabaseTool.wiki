# Oiski's Database Tool Wiki

### Welcome to Oiski's Database Tool Wiki
Here you will find information about the tool in general as well as how to implement it into your code. \
The tool features a handful of handy functions that can make it easier to establish a **local** `SQL Database`.

### Queries
Before you can utilize the tool in your code, you will need to predefine where to find the query data, which should be used to establish the database data.
These are the queries that must be present.
1. `AssembleQuery.txt`: _This query should create all the tables for the database_
2. `DeletionQuery.txt`: _This query should erase the data in the database. This would include procedures, tables and, of course, test data._
3. `PopulateQuery.txt`: _This query should populate tables with testdata_
4. `ProcedureQuery.txt`: _This query should create the stored procedures for the database_

It's **important** to note that these queries must be named exactly like written here and they must be placed inside a folder called `Queries` in the root folder for the application (_In the executing Directory_).
See the page for the [DatabaseTool](https://github.com/ZhakalenDk/Oiski.SQL.DatabaseTool/wiki/DatabaseTool) class for more information.
