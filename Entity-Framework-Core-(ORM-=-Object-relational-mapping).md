The project is using an ORM tool.
Entity Framework Core library enables a virtual database.
# /Data/SeniorLibraryContext.cs
**Every objects that we want to save in the database must be declared in this file as a type DbSet<Object> **
# /Models
**All data model must be declared here. In other words, the table in the database will follow attributes in these objects**
Therefore, to create a table : Create a new object in /Models then add it in the /Data/SeniorLibraryContext.cs as a DbSet<ObjectName>
After that, in terminal emulator : 
`dotnet ef migrations add NewMigration` _This is like a GitHub Commit and the string after add can be anything to name your migration_
`dotnet ef database update` _This is like a GitHub Push. Your new object will be created as a table in the database_
**!Warning** If you change the legacy object which the data already exists in the database in a drastic way (Change object when you already put the data into the database), The old data will cause a conflict making the web app crash when RUN.
My current solution is to drop the database and let Entity Framework create it again for you (By using migration add and database update).
To drop the database : `dotnet ef database drop`

### How-to use Entity Framework Core from the start
1.Install the CLI tools
In terminal emulator : `dotnet tool install --global dotnet-ef` **OR**
In visual studio : `Install-Package Microsoft.EntityFrameworkCore.Tools`
2.Add-Migration `dotnet ef migrations add MyFirstMigration`
3.Database-Update `dotnet ef database update`
4.After Build Success, tables are created in the database according to the code in /Models.
Each DbSet = A table