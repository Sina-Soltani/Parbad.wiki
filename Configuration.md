# How to configure Parbad?
Here you will learn how to configure Gateways, HttpContext and Database.

* Using Microsoft Dependency Injection (ASP.NET CORE)
* Using other Dependency Injection libraries (such as Autofac)
* Using no Dependency Injection

## Using Microsoft Dependency Injection (ASP.NET CORE)
**Startup.cs** file

```csharp
public void ConfigureServices(IServiceCollection services)
{
   services.AddMvc();

   services.AddParbad()
           .ConfigureGateways(gateways =>
           {
              gateways
                   .AddMellat()
                   .WithOptions(options =>
                   {
                      options.TerminalId = 123;
                      options.UserName = "MyId";
                      options.UserPassword = "MyPassword";
                   });

              gateways
                   .AddParbadVirtual()
                   .WithOptions(options => options.GatewayPath = "/MyVirtualGateway");
           })
           .ConfigureHttpContext(builder => builder.UseDefaultAspNetCore())
           .ConfigureDatabase(builder =>
           {
              // In-Memory (For testing and development only)
              builder.UseInMemoryDatabase("MyDatabase");

              // SQL Server
              //builder.UseSqlServer("Connection String", options => options.UseParbadMigrations());

              // MySQL
              //builder.UseMySQL("Connection String", options => options.UseParbadMigrations());

              // Sqlite
              //builder.UseSqlite("Connection String");
           })
           .ConfigureDatabaseInitializers(builder =>
           {
              // For In-Memory
              builder.CreateDatabase();

              // (SQL Server, MySQL, etc.)
              //builder.CreateAndMigrateDatabase();

              // (Sqlite, etc.)
              //builder.DeleteAndCreateDatabase();

              // Define a custom database initializer
              //builder.UseInitializer(async context =>
              //{
              //    await context.Database.EnsureDeletedAsync();
              //    await context.Database.EnsureCreatedAsync();
              //    await context.Database.MigrateAsync();
              //});
           });
}
```
So you can inject the **IOnlinePayment** interface wherever you need.

## Using other Dependency Injection libraries (such as Autofac)
**Startup.cs** file

```csharp
public void Configuration(IAppBuilder app)
{
   var parbadBuilder = ParbadBuilder.CreateDefaultBuilder()
           .ConfigureGateways(gateways =>
           {
              gateways
                   .AddMellat()
                   .WithOptions(options =>
                   {
                      options.TerminalId = 123;
                      options.UserName = "MyId";
                      options.UserPassword = "MyPassword";
                   });

              gateways
                   .AddParbadVirtual()
                   .WithOptions(options => options.GatewayPath = "/MyVirtualGateway");
           })
           .ConfigureHttpContext(builder => builder.UseOwinFromCurrentHttpContext())
           .ConfigureDatabase(builder =>
           {
              // In-Memory (For testing and development only)
              builder.UseInMemoryDatabase("MyDatabase");

              // SQL Server
              //builder.UseSqlServer("Connection String", options => options.UseParbadMigrations());

              // MySQL
              //builder.UseMySQL("Connection String", options => options.UseParbadMigrations());

              // Sqlite
              //builder.UseSqlite("Connection String");
           })
           .ConfigureDatabaseInitializers(builder =>
           {
              // For In-Memory
              builder.CreateDatabase();

              // (SQL Server, MySQL, etc.)
              //builder.CreateAndMigrateDatabase();

              // (Sqlite, etc.)
              //builder.DeleteAndCreateDatabase();

              // Define a custom database initializer
              //builder.UseInitializer(async context =>
              //{
              //    await context.Database.EnsureDeletedAsync();
              //    await context.Database.EnsureCreatedAsync();
              //    await context.Database.MigrateAsync();
              //});
           });

   // Register Parbad using Autofac.
   containerBuilder.Populate(parbadBuilder.Services);
}
```
So you can inject the **IOnlinePayment** interface wherever you need.

## Using no Dependency Injection
**Startup.cs** file

```csharp
public void Configuration(IAppBuilder app)
{
   var parbadBuilder = ParbadBuilder.CreateDefaultBuilder()
           .ConfigureGateways(gateways =>
           {
              gateways
                   .AddMellat()
                   .WithOptions(options =>
                   {
                      options.TerminalId = 123;
                      options.UserName = "MyId";
                      options.UserPassword = "MyPassword";
                   });

              gateways
                   .AddParbadVirtual()
                   .WithOptions(options => options.GatewayPath = "/MyVirtualGateway");
           })
           .ConfigureHttpContext(builder => builder.UseOwinFromCurrentHttpContext())
           .ConfigureDatabase(builder =>
           {
              // In-Memory (For testing and development only)
              builder.UseInMemoryDatabase("MyDatabase");

              // SQL Server
              //builder.UseSqlServer("Connection String", options => options.UseParbadMigrations());

              // MySQL
              //builder.UseMySQL("Connection String", options => options.UseParbadMigrations());

              // Sqlite
              //builder.UseSqlite("Connection String");
           })
           .ConfigureDatabaseInitializers(builder =>
           {
              // For In-Memory
              builder.CreateDatabase();

              // (SQL Server, MySQL, etc.)
              //builder.CreateAndMigrateDatabase();

              // (Sqlite, etc.)
              //builder.DeleteAndCreateDatabase();

              // Define a custom database initializer
              //builder.UseInitializer(async context =>
              //{
              //    await context.Database.EnsureDeletedAsync();
              //    await context.Database.EnsureCreatedAsync();
              //    await context.Database.MigrateAsync();
              //});
           })
           .Build(); // Important for using the static class (StaticOnlinePayment)
}
```
You can now use **StaticOnlinePayment** class wherever you need.