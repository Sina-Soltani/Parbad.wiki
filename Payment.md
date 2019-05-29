* [Requesting a payment](https://github.com/Sina-Soltani/Parbad/wiki/Payment/#requesting-a-payment)
* [Verifying a payment](https://github.com/Sina-Soltani/Parbad/wiki/Payment/#verifying-a-payment)
* [Refunding a payment](https://github.com/Sina-Soltani/Parbad/wiki/Payment/#refunding-a-payment)

Before starting, depends on your application choose either IOnlinePayment interface or StaticOnlinePayment class.
[Learn more](https://github.com/Sina-Soltani/Parbad/wiki/Configuration/#general-configuration)

## Requesting a payment

```csharp
var result = _onlinePayment.Request([Gateway], [Tracking Number], [Amount], [Verify URL]);
```
* Gateway: Your selected gateway (Bank).
* Tracking Number: A unique number for each request.
* Amount: The amount that must be paid.
* Verify URL: An address in your website. Gateways redirect the clients to this URL for verifying the payment.

See also: The [Invoice Builder](https://github.com/Sina-Soltani/Parbad/wiki/Invoice-Builder).

### Samples:

### ASP.NET WebForms
```csharp
using Parbad;

protected void BtnPay_Click(object sender, EventArgs e)
{
    // استفاده به صورت استاتیک و بدون تزریق وابستگی

    var result = StaticOnlinePayment.Instance.Request(Gateways.Mellat, 123, 25000, "http://www.mywebsite.com/foo/bar/");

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
    var result = await _onlinePayment.RequestAsync(Gateways.Mellat, 123, 25000, "http://www.mywebsite.com/foo/bar/");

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
    var result = await _onlinePayment.RequestAsync(Gateways.Mellat, 123, 25000, "http://www.mywebsite.com/foo/bar/");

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
    var result = await _onlinePayment.VerifyAsync(invoice =>
    {
        // در این مرحله پَرباد به شما صورت حساب درخواست شده جهت تایید را می‌دهد
        // بنابراین شما می‌توانید اطلاعات صورتحساب را با پایگاه داده خود چک کنید
        // و در صورت لزوم تراکنش را لغو کنید
        // توجه: در صورتیکه قصد دارید تراکنش مورد نظر تایید نشود و مبلع به حساب کاربر برگشت داده شود، 
        // باید حتما درخواست را به صورت زیر لغو کنید
        // در صورت لغو درخواست، مبلغ پرداخت شده بین ۱۵ دقیقه تا ۳ روز به حساب مشتری برگشت داده می‌شود
        // مدت زمان برگشت مبلغ به حساب مشتری برای هر بانک متفاوت است

        // در این مثال، ما فاکتور مورد نظر را با توجه به شماره رهگیری در پایگاه داده خود بررسی می‌کنیم
        if (!Is_There_Still_Enough_SmartPhone_In_Shop(invoice.TrackingNumber))
        {
            // لغو عملیات پرداخت
            invoice.CancelPayment("We have no more smart phones to sell.");
        }
    });

    if (result.IsSucceed)
    {
        // پرداخت موفقیت آمیز بوده است. کد تراکنش بانکی را در پایگاه داده خود ذخیره کنید
        var transactionCode = result.TransactionCode; // کد تراکنش بانکی
    }
    else
    {
        // پرداخت به دلایلی موفقیت آمیز نبوده.
        // در صورت تمایل می‌توانید پراپرتی پیام در شئ نتیجه را مشاهده کنید و یا به کاربر نمایش دهید
    }
}
```

## Refunding a payment

```csharp
// کد رهگیری صورت حساب مورد نظر
var trackingNumber = 123;

var result = await _onlinePayment.RefundCompletelyAsync(trackingNumber);
```