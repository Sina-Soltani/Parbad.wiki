1. [General Configuration](https://github.com/Sina-Soltani/Parbad/wiki/Configuration#general-configuration)
   * [Using Microsoft Dependency Injection (such as ASP.NET CORE)](https://github.com/Sina-Soltani/Parbad/wiki/Configuration#using-microsoft-dependency-injection-such-as-aspnet-core)
   * [Using a Dependency Injection library (such as Autofac)](https://github.com/Sina-Soltani/Parbad/wiki/Configuration#using-a-dependency-injection-library-such-as-autofac)
   * [Using no Dependency Injection](https://github.com/Sina-Soltani/Parbad/wiki/Configuration#using-no-dependency-injection)
2. [Gateways](https://github.com/Sina-Soltani/Parbad/wiki/Configuration#gateways)
   * [Adding an account](https://github.com/Sina-Soltani/Parbad/wiki/Configuration#adding-an-account)
   * [Adding an account using IConfiguration (such as JSON files)](https://github.com/Sina-Soltani/Parbad/wiki/Configuration#adding-an-account-using-iconfiguration-such-as-json-files)
   * [Adding an account using a source (such as Database)](https://github.com/Sina-Soltani/Parbad/wiki/Configuration#adding-an-account-using-a-source-such-as-database)
   * [Adding multiple accounts](https://github.com/Sina-Soltani/Parbad/wiki/Configuration#adding-multiple-accounts)
3. [HttpContext](https://github.com/Sina-Soltani/Parbad/wiki/Configuration#httpcontext)
   * [ASP.NET WebForms & ASP.NET MVC](https://github.com/Sina-Soltani/Parbad/wiki/Configuration#aspnet-webforms--aspnet-mvc)
   * [ASP.NET CORE](https://github.com/Sina-Soltani/Parbad/wiki/Configuration#aspnet-core)
4. [Database](https://github.com/Sina-Soltani/Parbad/wiki/Configuration#database)
   * [Choosing a database provider](https://github.com/Sina-Soltani/Parbad/wiki/Configuration#choosing-a-database-provider)
   * [Database Initializer](https://github.com/Sina-Soltani/Parbad/wiki/Configuration#database-initializer)

# General Configuration

### Using Microsoft Dependency Injection (such as ASP.NET CORE)
**Startup.cs** file

```csharp
public void ConfigureServices(IServiceCollection services)
{
   services.AddMvc();

   services.AddParbad()
         //.configuration...
         //.configuration...
         //.configuration...
}
```
So you can inject the **IOnlinePayment** interface wherever you need.

### Using a Dependency Injection library (such as Autofac)
**Startup.cs** file

```csharp
public void Configuration(IAppBuilder app)
{
   var parbadBuilder = ParbadBuilder.CreateDefaultBuilder()
                                  //.configuration...
                                  //.configuration...
                                  //.configuration...

   // Register Parbad using Autofac or any other DI libraries.
   containerBuilder.Populate(parbadBuilder.Services);
}
```
So you can inject the **IOnlinePayment** interface wherever you need.

### Using no Dependency Injection
**Startup.cs** file

```csharp
public void Configuration(IAppBuilder app)
{
   var parbadBuilder = ParbadBuilder.CreateDefaultBuilder()
                                  //.configuration...
                                  //.configuration...
                                  //.configuration...
                                    .Build();
}
```
Note: It's important to call the **Build** method for using the static class **StaticOnlinePayment**.
You can now use the StaticOnlinePayment class wherever you need.

# Gateways

### Adding an account
First you need to add a gateway and then you can define the accounts of that gateway like so:

```csharp
.ConfigureGateways(gateways =>
{
   gateways
        .AddMellat()
        .WithAccounts(accounts =>
        {
           accounts.AddInMemory(account =>
           {
              account.TerminalId = 123;
              account.UserName = "MyId";
              account.UserPassword = "MyPassword";
           });
        });
})
```

### Adding an account using IConfiguration (such as JSON files)

A sample JSON file is something like this:
```
"Mellat": {
    "TerminalId": 123,
    "UserName": "MyUsername",
    "UserPassword": "MyPassword"
}
```

And use it like so:
```csharp
.ConfigureGateways(gateways =>
{
   gateways
        .AddMellat()
        .WithAccounts(accounts =>
        {
           accounts.AddFromConfiguration(Configuration.GetSection("Section Name"));
        });
})
```

### Adding an account using a source (such as database)
If you have to define the accounts using a source such as database or a service, you need to define a custom source and then add the accounts inside your source.

This is an example of adding Mellat Gateway accounts using a service.
```csharp
public class MellatAccountSource : IGatewayAccountSource<MellatGatewayAccount>
{
    private readonly IMySettingsService _settingsService;

    public MellatAccountSource(IMySettingsService settingsService)
    {
        _settingsService = settingsService;
    }

    public async Task AddAccountsAsync(IGatewayAccountCollection<MellatGatewayAccount> accounts)
    {
        var mellatAccountSettings = _settingsService.GetSettings();

        accounts.Add(mellatAccountSettings);
    }
}
```

Then all you need to do is to tell Parbad about your custom source like so:
```csharp
.ConfigureGateways(gateways =>
{
   gateways
        .AddMellat()
        .WithAccounts(accounts =>
        {
           accounts.Add<MellatAccountSource>(ServiceLifetime.Transient);
        });
})
```
Note: As you see, you can also use Dependency Injection and inject the services that you need inside your source.

Note: The injected services must be registered using your dependency injection before. Otherwise Parbad cannot create the source.

### Adding multiple accounts
```csharp
.ConfigureGateways(gateways =>
{
   gateways
        .AddMellat()
        .WithAccounts(accounts =>
        {
           accounts.AddInMemory(account =>
           {
              account.Name = "Account 1";
              // other settings
           });

           accounts.AddInMemory(account =>
           {
              account.Name = "Account 2";
              // other settings
           });
        });
})
```
See also: [Requesting a payment with a specific account](https://github.com/Sina-Soltani/Parbad/wiki/Invoice-Builder#requesting-a-payment-with-a-specific-account)

# HttpContext

Parbad uses HttpContext for communicating with gateway.
See also the [Installation](https://github.com/Sina-Soltani/Parbad/wiki/Installation) page.

### ASP.NET WebForms & ASP.NET MVC
```csharp
.ConfigureHttpContext(builder => builder.UseOwinFromCurrentHttpContext())
```
Note: The method _builder.UseOwin_ has already other overloads that you can use.

### ASP.NET CORE
```csharp
.ConfigureHttpContext(builder => builder.UseDefaultAspNetCore())
```

# Database

Parbad uses the EnityFramework CORE for saving/loading the payment information.

**Note:**
Parbad database is **ONLY** for internal operations** like saving and loading the payment information.
You will get the important information (such as Tracking Number, Amount, Transaction Code) when you request a payment or verify a requested payment using the **Result** objects. You don't need to know about this database or merge it with your own db.

### Choosing a database provider
```csharp
.ConfigureDatabase(builder =>
{
   // In-Memory (For testing and development only)
   builder.UseInMemoryDatabase("MyDatabase");

   // SQL Server
   builder.UseSqlServer("Connection String", options => options.UseParbadMigrations());

   // MySQL
   builder.UseMySQL("Connection String", options => options.UseParbadMigrations());

   // Sqlite
   builder.UseSqlite("Connection String");
})
```
Note: The method _options.UseParbadMigrations()_ equals to this method:
```csharp
options.MigrationsAssembly("Parbad")
```

### Database Initializer
Database Initializer can be used for creating, deleting, migrating and seeding the database.
You can decide how the database must be initialized by using one or multiple Database Initializer.
```csharp
.ConfigureDatabaseInitializers(builder =>
{
   // For creating
   builder.CreateDatabase();

   // For creating and migrating
   builder.CreateAndMigrateDatabase();

   // For deleting and recreating
   builder.DeleteAndCreateDatabase();

   // Define a custom database initializer
   builder.UseInitializer(async context =>
   {
      await context.Database.EnsureDeletedAsync();
      await context.Database.EnsureCreatedAsync();
      await context.Database.MigrateAsync();
   });
})
```