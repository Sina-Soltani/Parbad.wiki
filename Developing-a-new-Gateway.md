## How to create a new Gateway and publishing it in Nuget.org

### Creating the project
First of all, let's create the project.
* Open the Visual Studio
* Create a Class Library project (.NET Standard 2 or later)
* Let's name the project: **MyGateway.Gateway.Parbad** (This is the name of your nuget package that users will see)

### Creating the Gateway Account

We start with defining the Account class like so:
```csharp
public class MyGatewayAccount : GatewayAccount
{
   public int MyPropertyA { get; set; }

   public int MyPropertyB { get; set; }
}
```
### Implementing the Gateway

Then define your gateway class and implement the methods:
```csharp
public class MyGateway : Gateway<MyGatewayAccount>
{
   public Task<IPaymentRequestResult> RequestAsnyc(Invoice invoice, CancellationToken cancellationToken = default)
   {
      // implementation...
   }

   public Task<IPaymentVerifyResult> VerifyAsnyc(VerifyContext context, CancellationToken cancellationToken = default)
   {
      // implementation...
   }

   public Task<IPaymentRefundResult> RefundAsnyc(RefundInvoice invoice, Money amount, CancellationToken cancellationToken = default)
   {
      // implementation...
   }
}
```

Until here is everything done with the definitions.

### Creating the extension methods

Let's create some extension methods to make it easier for users to use our gateway.
```csharp
public static class MyGatewayBuilderExtensions
{
   public static IGatewayConfigurationBuilder<MyGateway> AddMyGateway(this IGatewayBuilder builder)
   {
      return builder.AddGateway<MyGateway>(new Uri("The URL of the gateway's API / WebService "));
   }

   public static IGatewayConfigurationBuilder<MyGateway> WithAccounts(this IGatewayConfigurationBuilder<MyGateway> builder, Action<IGatewayAccountBuilder<MyGatewayAccount>> configureAccounts)
   {
      return builder.WithAccounts(configureAccounts);
   }
}
```

### All Done.
Congratulations. You defined a gateway.