* [Requesting a payment](https://github.com/Sina-Soltani/Parbad/wiki/Payment#requesting-a-payment)
  * [ASP.NET CORE](#aspnet-CORE)
  * [ASP.NET MVC](#aspnet-mvc)
  * [ASP.NET WebForms](#aspnet-webforms)
  * [APIs and Client-Side Applications](#apis-and-client-side-applications)
* [Verifying a payment](https://github.com/Sina-Soltani/Parbad/wiki/Payment#verifying-a-payment)
* [Refunding a payment](https://github.com/Sina-Soltani/Parbad/wiki/Payment#refunding-a-payment)

Before starting, depends on your application choose either IOnlinePayment interface or StaticOnlinePayment class.
[Learn more](https://github.com/Sina-Soltani/Parbad/wiki/Configuration#general-configuration)

## Requesting a payment

```csharp
var result = _onlinePayment.Request([Gateway Name], [Tracking Number], [Amount], [Verify URL]);
```
* Gateway: The invoice will be sent to this gateway. 
* Tracking Number: A unique number for each request.
* Amount: The amount that must be paid.
* Verify URL: Or Callback URL, is an address in your website. Gateways redirect the clients to this URL for verifying the payment.

The gateways names are:
* Mellat
* Melli
* Saman
* Parsian
* Pasargad
* IranKish
* ZarinPal
* PayIr
* IdPay
* ParbadVirtual

**Note:** Gateway name is **not** case sensitive. "Mellat" = "mellat" = "MELLAT"

You can also use the [Invoice Builder](https://github.com/Sina-Soltani/Parbad/wiki/Invoice-Builder).

### Samples:

### ASP.NET CORE
```csharp
using Parbad.AspNetCore;

private readonly IOnlinePayment _onlinePayment;

public PaymentController(IOnlinePayment onlinePayment)
{
    _onlinePayment = onlinePayment;
}

public async Task<IActionResult> Pay()
{
    var result = await _onlinePayment.RequestAsync("Mellat", 123, 25000, "http://www.mywebsite.com/foo/bar/");

    if (result.IsSucceed)
    {
        // Don't forget to save the TrackingNumber inside your database.

        // It will redirect the client to the gateway.
        return result.GatewayTransporter.TransportToGateway();
    }
    else
    {
        // The request was not successful. You can see the Message property for more information.
    }
}
```

### ASP.NET MVC
```csharp
using Parbad.Mvc5;

private readonly IOnlinePayment _onlinePayment;

public PaymentController(IOnlinePayment onlinePayment)
{
    _onlinePayment = onlinePayment;
}

public async Task<ActionResult> Pay()
{
    var result = await _onlinePayment.RequestAsync("Mellat", 123, 25000, "http://www.mywebsite.com/foo/bar/");

    if (result.IsSucceed)
    {
        // Don't forget to save the TrackingNumber inside your database.

        // It will redirect the client to the gateway.
        return result.GatewayTransporter.TransportToGateway();
    }
    else
    {
        // The request was not successful. You can see the Message property for more information.
    }
}
```

### ASP.NET WebForms
```csharp
using Parbad;

protected async void BtnPay_Click(object sender, EventArgs e)
{
    // Static Usage
    var result = await StaticOnlinePayment.Instance.RequestAsync("Mellat", 123, 25000, "http://www.mywebsite.com/foo/bar/");

    if (result.IsSucceed)
    {
        // Don't forget to save the TrackingNumber inside your database.

        // It will redirect the client to the gateway.
        result.GatewayTransporter.Transport();
    }
    else
    {
        // The request was not successful. You can see the Message property for more information.
    }
}
```

### APIs and Client-Side Applications
For APIs and Client-Side applications such as Angular, React and Vue you can send the `Descriptor` to the client.
The `Descriptor` contains all information which you need for transportation.

```csharp
using Parbad.AspNetCore;

private readonly IOnlinePayment _onlinePayment;

public PaymentController(IOnlinePayment onlinePayment)
{
    _onlinePayment = onlinePayment;
}

public async Task<IActionResult> Pay()
{
    var result = await _onlinePayment.RequestAsync("Mellat", 123, 25000, "http://www.mywebsite.com/foo/bar/");

    if (result.IsSucceed)
    {
        // Don't forget to save the TrackingNumber inside your database.

        // Descriptor contains all information about the transportation to the specified gateway.
        return Ok(result.GatewayTransporter.Descriptor);
    }
    else
    {
        // The request was not successful. You can see the Message property for more information.
    }
}
```

## Verifying a payment
When clients return from gateways, you need to check whether they have paid or not.

```csharp
public async Task<IActionResult> Verify()
{
   var invoice = await _onlinePayment.FetchAsync();

   // Check if the invoice is new or it's already processed before.
   if (invoice.Status == PaymentFetchResultStatus.AlreadyProcessed)
   {
      // You can also see if the invoice is already verified before.
      var isAlreadyVerified = invoice.IsAlreadyVerified;
      return Content("The payment is already processed before.");
   }

   // An example of checking the invoice in your website.
   if (!Is_There_Still_Product_In_Shop(invoice.TrackingNumber))
   {
      var cancelResult = await _onlinePayment.CancelAsync(invoice, cancellationReason: "Sorry, We have no more products to sell.");

      return View("CancelResult", cancelResult);
   }

   var verifyResult = await _onlinePayment.VerifyAsync(invoice);

   return View(verifyResult);
}
```

## Refunding a payment

```csharp
var trackingNumber = 123;

var result = _onlinePayment.RefundCompletely(trackingNumber);
```