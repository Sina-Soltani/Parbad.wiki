The Virtual Gateway is a simple internal gateway that simulates the online payment process, which helps the application development and testing.
In another word, you don't need to have a real bank account to test your application.

![Virtual Gateway](https://github.com/Sina-Soltani/Parbad/blob/master/images/ParbadVirtualGateway.v2.png)

* [Configuration](https://github.com/Sina-Soltani/Parbad/wiki/Virtual-Gateway#configuration)
* [Enabling the Virtual Gateway](https://github.com/Sina-Soltani/Parbad/wiki/Virtual-Gateway#enabling-the-virtual-gateway)
* * [ASP.NET CORE](https://github.com/Sina-Soltani/Parbad/wiki/Virtual-Gateway#aspnet-core)
* * [ASP.NET MVC](https://github.com/Sina-Soltani/Parbad/wiki/Virtual-Gateway#aspnet-mvc)
* * [ASP.NET WebForms](https://github.com/Sina-Soltani/Parbad/wiki/Virtual-Gateway#aspnet-webforms)
* [Usage](https://github.com/Sina-Soltani/Parbad/wiki/Virtual-Gateway#usage)

## Configuration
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

## Enabling the Virtual Gateway

### ASP.NET CORE
Install the ASP.NET CORE package:
```
Install-Package Parbad.AspNetCore
```
`Startup.cs` file:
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

### ASP.NET MVC
Install the ASP.NET MVC package:
```
Install-Package Parbad.Mvc5
```
`Startup.cs` file:

```csharp
public void Configuration(IAppBuilder app)
{
   var parbadBuilder = ParbadBuilder.CreateDefaultBuilder()
                                    // configurations

   // Register Parbad using a DI library such as Autofac.
   containerBuilder.Populate(parbadBuilder.Services);

   // Add the Parbad Virtual Gateway
   // Get IServiceProvider required by Parbad Virtual Gateway from the DI library.
   var serviceProvider = container.Resolve<IServiceProvider>();
   app.UseParbadVirtualGateway(serviceProvider);
}
```

### ASP.NET WebForms
Install the ASP.NET WebForms package:
```
Install-Package Parbad.Owin
```
`Startup.cs` file:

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

## Usage
```csharp
var result = await _onlinePayment.RequestAsync(invoice =>
{
   invoice
      .SetTrackingNumber(123)
      .SetAmount(2000)
      .SetCallbackUrl("http://www.mywebsite.com/foo/bar/")
      .SetGateway("ParbadVirtual")
      // OR
      .UseParbadVirtual()
});

if (result.IsSucceed)
{
   return result.GatewayTransporter.TransportToGateway();
}
```

Parbad will redirect the client to Virtual Gateway.