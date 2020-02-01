1. [General Configuration](https://github.com/Sina-Soltani/Parbad/wiki/Configuration#general-configuration)
   * [Using Microsoft Dependency Injection (such as ASP.NET CORE)](https://github.com/Sina-Soltani/Parbad/wiki/Configuration#using-microsoft-dependency-injection-such-as-aspnet-core)
   * [Using a Dependency Injection library (such as Autofac)](https://github.com/Sina-Soltani/Parbad/wiki/Configuration#using-a-dependency-injection-library-such-as-autofac)
   * [Using no Dependency Injection](https://github.com/Sina-Soltani/Parbad/wiki/Configuration#using-no-dependency-injection)
2. [Gateways](https://github.com/Sina-Soltani/Parbad/wiki/Configuration#gateways)
   * [Adding an account](https://github.com/Sina-Soltani/Parbad/wiki/Configuration#adding-an-account)
   * [Adding an account using IConfiguration (such as JSON files)](https://github.com/Sina-Soltani/Parbad/wiki/Configuration#adding-an-account-using-iconfiguration-such-as-json-files)
   * [Adding an account using a custom source (such as Database)](https://github.com/Sina-Soltani/Parbad/wiki/Configuration#adding-an-account-using-a-custom-source-such-as-database)
   * [Adding multiple accounts](https://github.com/Sina-Soltani/Parbad/wiki/Configuration#adding-multiple-accounts)
3. [Web Application Integration](https://github.com/Sina-Soltani/Parbad/wiki/Configuration#web-application-integration)
   * [ASP.NET CORE](https://github.com/Sina-Soltani/Parbad/wiki/Configuration#aspnet-core)
   * [ASP.NET MVC & ASP.NET WebForms](https://github.com/Sina-Soltani/Parbad/wiki/Configuration#aspnet-mvc--aspnet-webforms)
4. [Storage](https://github.com/Sina-Soltani/Parbad/wiki/Configuration#storage)
   * [Using Cached Storages (Memory Cache, Distributed Cache)](https://github.com/Sina-Soltani/Parbad/wiki/Configuration#using-cached-storage)
   * [Using EntityFramework Core](https://github.com/Sina-Soltani/Parbad/wiki/Configuration#using-entityframework-core)
   * [Using Custom Storage](https://github.com/Sina-Soltani/Parbad/wiki/Configuration#using-a-custom-storage)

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
First you need to add a gateway and then you can define the accounts of that gateway as follows:

```csharp
.ConfigureGateways(gateways =>
{
   gateways
        .AddMellat()
        .WithAccounts(source =>
        {
           source.AddInMemory(account =>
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

And use it as follows:
```csharp
.ConfigureGateways(gateways =>
{
   gateways
        .AddMellat()
        .WithAccounts(source =>
        {
           source.AddFromConfiguration(Configuration.GetSection("Section Name"));
        });
})
```

### Adding an account using a custom source (such as database)
For adding the accounts using a source such as database or a service, you need to define a custom source and then add the accounts inside the source.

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
        var settings = await _settingsService.GetSettingsAsync();

        accounts.Add(new MellatGatewayAccount
        {
           TerminalId = settings.TerminalId,
           UserName = settings.UserName,
           UserPassword = settings.UserPassword
        });
    }
}
```
Note: As you see, you can also inject the services that you need inside your source. The injected services (IMySettingService in the above example) must be registered using your DI library before. Otherwise Parbad cannot create the source.

Then all you need to do is to tell Parbad about your custom source as follows:
```csharp
.ConfigureGateways(gateways =>
{
   gateways
        .AddMellat()
        .WithAccounts(source =>
        {
           source.Add<MellatAccountSource>(ServiceLifetime.Transient);
        });
})
```

### Adding multiple accounts
```csharp
.ConfigureGateways(gateways =>
{
   gateways
        .AddMellat()
        .WithAccounts(source =>
        {
           source.AddInMemory(account =>
           {
              account.Name = "Account 1";
              // other settings
           });

           source.AddInMemory(account =>
           {
              account.Name = "Account 2";
              // other settings
           });
        });
})
```
See also: [Requesting a payment with a specific account](https://github.com/Sina-Soltani/Parbad/wiki/Invoice-Builder#requesting-a-payment-with-a-specific-account)

# Web Application Integration

### ASP.NET CORE
```csharp
.ConfigureHttpContext(builder => builder.UseDefaultAspNetCore())
```

### ASP.NET MVC & ASP.NET WebForms
```csharp
.ConfigureHttpContext(builder => builder.UseOwinFromCurrentHttpContext())
```
Note: The method _builder.UseOwin_ also has other overloads that you can use.

See also the [Installation](https://github.com/Sina-Soltani/Parbad/wiki/Installation) page.

# Storage

Storage is where Parbad saves and loads the payment information.

You can configure the storage by:
* Using the pre-defined storages.
    * [Memory Cache and Distributed Cache](https://github.com/Sina-Soltani/Parbad/wiki/Configuration#using-cached-storage)
    * [EntityFramework Core](https://github.com/Sina-Soltani/Parbad/wiki/Configuration#using-entityframework-core)
* [Using a custom storage](https://github.com/Sina-Soltani/Parbad/wiki/Configuration#using-a-custom-storage)

### Using Cached Storage
It's a suitable storage for testing and developing your applications. But don't use it for production.

Nuget Package Manager:
```
Install-Package Parbad.Storage.Cache
```
.NET CLI:
```
dotnet add package Parbad.Storage.Cache
```

Memory Cache usage:
```csharp
.ConfigureStorage(builder => builder.UseMemoryCache());
```

Distributed Cache usage:
```csharp
.ConfigureStorage(builder => builder.UseDistributedCache());
```
Note: Make sure that you already added a distributed cache provider such as Redis or InMemoryDistributedCache.

### Using EntityFramework Core

If you can have a separate database for Parbad storage and also you want Parbad to take care of all database operations then you should use this storage. By using this storage Parbad can automatically create and migrate the database and also it saves and loads the data itself. You have also the ability to use many database providers such as SQL Server, Sqlite, MySql and so on.

Nuget Package Manager:
```
Install-Package Parbad.Storage.EntityFrameworkCore
```
.NET CLI:
```
dotnet add package Parbad.Storage.EntityFrameworkCore
```

Usage:
```csharp
.ConfigureStorage(builder =>
{
   builder.UseEntityFrameworkCore(ef => ef.UseSqlServer("Connection String", options => options.UseParbadMigrations()))
})
```
Note: The method _options.UseParbadMigrations()_ equals to:
```csharp
options.MigrationsAssembly("Parbad.Storage.EntityFrameworkCore")
```

**EntityFramework Database Initializer**

Database Initializer can be used for creating, deleting, migrating and seeding the database.
You can decide how the database must be initialized by using one or multiple Database Initializer.
```csharp
.ConfigureStorage(builder =>
{
   builder
      .UseEntityFrameworkCore(ef => ef.UseSqlServer("Connection String", options => options.UseParbadMigrations()))
      .ConfigureDatabaseInitializers(builder =>
      {
         // For creating
         builder.CreateDatabase();

         // For creating and migrating
         builder.CreateAndMigrateDatabase();

         // For deleting and recreating
         builder.DeleteAndCreateDatabase();

         // Define a custom database initializer
         builder.AddInitializer(async context =>
         {
            await context.Database.MigrateAsync();
         });
      });
})
```

**Note:**
Parbad database is **ONLY FOR INTERNAL OPERATIONS** like saving and loading the payment information.
You will get the important information (such as Tracking Number, Amount, Transaction Code) when you request a payment or verify a requested payment using the **Result** objects. You don't need to know about this database or merge it with your own db.

### Using a custom storage

If for any reasons you want to use your specific storage then you can implement the _IStorage_ interface as follows:
```csharp
public class MyStorage : IStorage
{
   // implementations here...
}
```
Note: You can also inject any service inside your storage if you need. The injected services must be registered with your dependency injection.

Now just add it like so:
```csharp
.ConfigureStorage(builder => builder.AddStorage(new MyStorage()));

// or

.ConfigureStorage(builder => builder.AddStorage<MyStorage>([SERVICE LIFETIME]));

// or

.ConfigureStorage(builder => builder.AddStorage<MyStorage>(provider => new MyStorage(), [SERVICE LIFETIME]));
```

## Data Model

### Payment
Property name | .Net type | SQL type
------------ | ------------- | -------------
Id | long | bigint
TrackingNumber | long | bigint
Amount | decimal | decimal(18,2)
Token | string | nvarchar(max)
TransactionCode | string | nvarchar(max)
GatewayName | string | nvarchar(max)
GatewayAccountName | string | nvarchar(max)
IsCompleted | bool | bit
IsPaid | bool | bit

### Transaction
Property name | .Net type | SQL type
------------ | ------------- | -------------
Id | long | bigint
Amount | decimal | decimal(18,2)
Type | TransactionType | tinyint
IsSucceed | bool | bit
Message | string | nvarchar(max)
AdditionalData | string | nvarchar(max)
PaymentId | long | bigint

**Note**: You must create unique ID for Payment and Transaction.