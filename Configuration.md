# How to configure Parbad?
Here you will learn how to configure Gateways, HttpContext and Database.

* Using Microsoft Dependency Injection (ASP.NET CORE)
* Using other Dependency Injection libraries (such as Autofac)
* Using no Dependency Injection

***
### Note:
Parbad database is **ONLY** for **INTERNAL OPERATIONS**.
You will get the important information (such as Tracking Number, Amount, Transaction Code) when you request a payment or verify a requested payment.

***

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

# Configuring the gateways dynamically

Dynamic configuration gives you an option to configure the gateways dynamically. For example using your database or a JSON file.

### Defining a custom provider

Here we define a dynamic gateway options provider for Mellat Gateway:

```csharp
public class MellatOptionsProvider : IParbadOptionsProvider<MellatGatewayOptions>
{
    private readonly IMySettingsService _settingsService;

    public MellatOptionsProvider(IMySettingsService settingsService)
    {
        _settingsService = settingsService;
    }

    public void Provide(MellatGatewayOptions options)
    {
        var settings = _settingsService.GetSettings();

        options.TerminalId = settings.TerminalId;
        options.UserName = settings.UserName;
        options.UserPassword = settings.UserPassword;
    }
}
```

As you see, you can also use Dependency Injection and inject the services that you need inside the provider.
Note: The injected services must be registered before using your dependency injection. Otherwise Parbad cannot create the provider.

### Set the provider

Now it's time to set your dynamic provider as the default provider.

```csharp
services.AddParbad()
        .ConfigureGateways(gateways =>
        {
            gateways
                .AddMellat()
                .WithOptionsProvider<MellatOptionsProvider>(ServiceLifetime.Transient);
        });
```

Done.

## Dynamic Configuration using a JSON file

inside your JSON configuration file define the configuration for the gateway that you want like so:

```
"Mellat": {
    "TerminalId": 123,
    "UserName": "MyUsername",
    "UserPassword": "MyPassword"
}
```

Then let Parbad know about your JSON configuration like so:

```csharp
services.AddParbad()
        .ConfigureGateways(gateways =>
        {
            gateways
                .AddMellat()
                .WithConfiguration(IConfiguration.GetSection("Mellat");
        });
```

Done.