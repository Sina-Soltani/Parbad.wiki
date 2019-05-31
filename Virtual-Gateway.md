Virtual Gateway is a very simple simulated gateway which lets you to pay or cancel a payment.
In another word, you don't need to have a real bank account to test your application.


To use the Virtual Gateway, first you need to configure it.

```csharp
   services.AddParbad()
           .ConfigureGateways(gateways =>
           {
              gateways
                   .AddParbadVirtual()
                   .WithOptions(options => options.GatewayPath = "/MyVirtualGateway");
           })
```
**Note**: Make sure that the _GatewayPath_ starts with a "/".

Then register the virtual gateway middleware.

### ASP.NET WebForms
**Startup.cs** file

```csharp
public void Configuration(IAppBuilder app)
{
   var parbadBuilder = ParbadBuilder.CreateDefaultBuilder()
                                    // configurations
                                    .Build();

   // Add the Parbad Virtual Gateway
   app.UseParbadVirtualGateway(parbadBuilder.Services);
}
```

### ASP.NET MVC
**Startup.cs** file

```csharp
public void Configuration(IAppBuilder app)
{
   var parbadBuilder = ParbadBuilder.CreateDefaultBuilder()
                                    // configurations

   // Register Parbad using Autofac.
   containerBuilder.Populate(parbadBuilder.Services);

   // Add the Parbad Virtual Gateway
   // Get IServiceProvider required by Parbad Virtual Gateway from Autofac (or your Dependency Injection library).
   var serviceProvider = container.Resolve<IServiceProvider>();
   app.UseParbadVirtualGateway(serviceProvider);
}
```

### ASP.NET CORE

```csharp
public void Configure(IApplicationBuilder app, IHostingEnvironment env)
{
   app.UseMvc(routes =>
   {
      routes.MapRoute(
               name: "default",
               template: "{controller=Home}/{action=Index}/{id?}");
   });

   // Register the Virtual Gateway
   app.UseParbadVirtualGateway();
}
```

## Usage
```csharp
var result = _onlinePayment.Request(Gateways.ParbadVirtualGateway, 123, 25000, "http://www.mywebsite.com/foo/bar/");
```


Parbad will redirect the client to Virtual Gateway:


![Virtual Gateway](https://raw.githubusercontent.com/Sina-Soltani/Parbad/2.1.0/images/ParbadVirtualGateway.v2.png)