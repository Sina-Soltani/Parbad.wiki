Database Initializer helps you to create, delete, migrate and seed the Parbad database.

For example if you are using **SQL Server**, then you can initialize the Parbad database like so:
```csharp
services.AddParbad()
           .ConfigureDatabase(builder =>
           {
              // SQL Server
              builder.UseSqlServer("Connection String", options => options.UseParbadMigrations());
           })
           .ConfigureDatabaseInitializers(builder =>
           {
              builder.CreateAndMigrateDatabase();
           });
```
The command _builder.CreateAndMigrateDatabase()_ equals to the following command:
```csharp
DbContext.Database.Migrate();
```

You yourself can also define how the database must be initialized like so:
```csharp
services.AddParbad()
           .ConfigureDatabase(builder =>
           {
              // Choose your Entity Framework provider (SQL Server, MySql, Sqlite, etc.)
              builder.Use....
           })
           .ConfigureDatabaseInitializers(builder =>
           {
              builder.UseInitializer(async context =>
              {
                  await context.Database.EnsureDeletedAsync();

                  // OR
                  await context.Database.EnsureCreatedAsync();

                  // OR
                  await context.Database.MigrateAsync();
              });
           });
```

If your database provider is a relational database (such as SQL Server) make sure that you use the _UseParbadMigrations()_ method. You can see the example above.