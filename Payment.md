* [Requesting a payment](https://github.com/Sina-Soltani/Parbad/wiki/Payment#requesting-a-payment)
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

### ASP.NET WebForms
```csharp
using Parbad;

protected void BtnPay_Click(object sender, EventArgs e)
{
    // استفاده به صورت استاتیک و بدون تزریق وابستگی

    var result = StaticOnlinePayment.Instance.Request("Mellat", 123, 25000, "http://www.mywebsite.com/foo/bar/");

    if (result.IsSucceed)
    {
        // شما باید کد رهگیری که در شئ نتیجه است را، برای فاکتور مورد نظر در پایگاه داده خودتان ذخیره کنید

        // کاربر را به سمت درگاه بانکی هدایت میکند
        result.GatewayTransporter.Transport();
    }
    else
    {
        // درخواست پرداخت موفقیت آمیز نبود
    }
}
```

### ASP.NET MVC
```csharp
using Parbad.Mvc5;

private readonly IOnlinePayment _onlinePayment;

// تزریق وابستگی به کنترلر
public PaymentController(IOnlinePayment onlinePayment)
{
    _onlinePayment = onlinePayment;
}

public async Task<ActionResult> Pay()
{
    var result = await _onlinePayment.RequestAsync("Mellat", 123, 25000, "http://www.mywebsite.com/foo/bar/");

    if (result.IsSucceed)
    {
        // شما باید کد رهگیری که در شئ نتیجه است را، برای فاکتور مورد نظر در پایگاه داده خودتان ذخیره کنید

        // کاربر را به سمت درگاه بانکی هدایت میکند
        return result.GatewayTransporter.TransportToGateway();
    }
    else
    {
        // درخواست پرداخت موفقیت آمیز نبود
    }
}
```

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
        // شما باید کد رهگیری که در شئ نتیجه است را، برای فاکتور مورد نظر در پایگاه داده خودتان ذخیره کنید

        // کاربر را به سمت درگاه بانکی هدایت میکند
        return result.GatewayTransporter.TransportToGateway();
    }
    else
    {
        // do something else
    }
}
```

## Verifying a payment
When clients return from gateways, you need to check whether they have paid or not.

```csharp
public async Task<IActionResult> Verify()
{
   var invoice = await _onlinePayment.FetchAsync();

   // Decide here if the invoice must be verified or canceled.
   if (Is_There_Still_Product_In_Shop(invoice.TrackingNumber))
   {
      // Verify the payment.
      var verifyResult = await _onlinePayment.VerifyAsync(invoice);

      // Save verifyResult.TransactionCode inside your database.
   }
   else
   {
      // Cancel the payment.
      var cancelResult = await _onlinePayment.CancelAsync(invoice, cancellationReason: "Sorry, We have no more products to sell.");
   }
}

```

## Refunding a payment

```csharp
// کد رهگیری صورت حساب مورد نظر
var trackingNumber = 123;

var result = _onlinePayment.RefundCompletely(trackingNumber);
```