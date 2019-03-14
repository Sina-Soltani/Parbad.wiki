
# Parbad

[مشاهده مقاله به فارسی](https://www.dotnettips.info/post/2880/%d9%be%d8%b1%d8%a8%d8%a7%d8%af-%d8%b1%d8%a7%d9%87%d9%86%d9%85%d8%a7%db%8c-%d8%a7%d8%aa%d8%b5%d8%a7%d9%84-%d9%88-%d9%be%db%8c%d8%a7%d8%af%d9%87%e2%80%8c%d8%b3%d8%a7%d8%b2%db%8c-%d8%af%d8%b1%da%af%d8%a7%d9%87%e2%80%8c%d9%87%d8%a7%db%8c-%d8%a7%db%8c%d9%86%d8%aa%d8%b1%d9%86%d8%aa%db%8c-%d8%b4%d8%a8%da%a9%d9%87-%d8%b4%d8%aa%d8%a7%d8%a8)

Parbad is an integrated online payment library which helps developers and site owners to add the online payment ability to their websites.
It provides a solution to perform payment request, verify the requested payment and refund a payment. 
Parbad can communicate with the most popular banks in Iran like: Mellat, Parsian, Tejarat, Saman and Pasargad. These providers are also called , Shetab Network.

### Benefits and Features
* بدون نیاز به هیچگونه وب سرویس و یا دانش پیاده سازی سیستم های پرداخت آنلاین
* انجام پرداخت فقط با نوشتن ۳ خط کد
* طراحی کاملا یکپارچه برای ارسال و دریافت اطلاعات با تمامی بانک ها
* درگاه مجازی، برای شبیه‌ سازی عملیات پرداخت
* استفاده از تکنولوژی‌های مدرن واستاندارد معرفی شده توسط مایکروسافت
* امکان استفاده از پروکسی برای سرور‌های خارج از ایران در صورت نیاز
* Supports .NET Standard >= 2.0, .NET CORE >= 2, .NET Framework >= 4.6.1

### Gateways status

| Gateway                  | Status     | Information |
| ------------------------ |:----------:| ----------- |
| Mellat	           | Tested     | 👍  |
| Saman			   | Tested     | 👍  |
| Parsian		   | Tested     | 👍  |
| Pasargad		   | Tested     | 👍  |
| Iran Kish	(Tejarat)  | Tested     | 👍  |
| Melli (Sadad)		   | Tested     | 👍  |
| Parbad Virtual Gateway   | Tested     | 👍  |


## Getting Started

* Installation
  * ASP.NET WebForms
  * ASP.NET MVC 4, 5
  * ASP.NET CORE

* [Basic operations](link)
  * [Requesting a payment](link)
  * [Verifying a payment](link)
  * [Refunding a payment](link)

* Configuration
  * Gateways
  * Messages
  * Http Context
  * Http Client
  * Database

* Advanced tutorial
  * Using the Invoice Builder
  * Using Virtual Gateway
  * Configuring options using JSON files
  * Configuring options using Options Provider
  * Using a proxy
  * Payment token providers
  * Dependency Injection
  * Logging

# Installation (via [Nuget](https://www.nuget.org/packages/Parbad/))

### ASP.NET WebForms
```
PM> Install-Package Parbad.AspNet
```
[_Nuget_](https://www.nuget.org/packages/Parbad.AspNet/)

### ASP.NET MVC 4, 5
```
PM> Install-Package Parbad.Mvc5
```
[_Nuget_](https://www.nuget.org/packages/Parbad.Mvc5/)

### ASP.NET CORE
```
PM> Install-Package Parbad.AspNetCore
```
[_Nuget_](https://www.nuget.org/packages/Parbad.AspNetCore/)

- - - -
# Basic tutorial

* [Requesting a payment](https://github.com/Sina-Soltani/Parbad/wiki/_new#requesting-a-payment)
* Verifying a payment
* Refunding a payment

- - - -
## Requesting a payment

Creating an invoice and redirecting the client to a gateway (Bank):
```csharp

var result = await _parbad.RequestAsync(Gateways.[Your Selected Gateway], [Tracking Number], [Amount], [Verify URL]);
```
* _[Tracking Number]_ A unique tracking number for each requests. It will be sent to the gateway. You can also use the [Invoice Builder](https://www.google.com) for generating tracking numbers automatically.
* _[Amount]_ The amount of the payment.
* _[Verify URL]_ A complete URL of your website. It will be used by the gateway for redirecting the client again to your website.

## Examples:

### ASP.NET WebForms
```csharp
var result = StaticParbad.Instance.Request(Gateways.Mellat, 123, 25000, "http://www.mywebsite.com/foo/bar/");

if (result.IsSucceed)
{
    // redirects the client to gateway.
    result.RedirectToGateway(Context);
}
else
{
    // do something else
}
```

### ASP.NET MVC (4, 5)
```csharp
using Parbad.Mvc5;

public async Task<ActionResult> Pay()
{
    var result = await StaticParbad.Instance.RequestAsync(Gateways.Mellat, 123, 25000, "http://www.mywebsite.com/foo/bar/");

    if (result.IsSucceed)
    {
        // redirects the client to gateway.
        return result.RedirectToGateway();
    }
    else
    {
        // do something else
    }
}
```
> Note that if you use [Deoendency Injection](https://www.google.com) in your application then you can inject the IParbad interface in your controller and use it instead of the static StaticParbad class.


### ASP.NET CORE
```csharp
using Parbad.AspNetCore;

private readonly IParbad _parbad;

public PaymentController(IParbad parbad)
{
    _parbad = parbad;
}

public async Task<IActionResult> Pay()
{
    var result = await _parbad.RequestAsync(Gateways.Mellat, 123, 25000, "http://www.mywebsite.com/foo/bar/");

    if (result.IsSucceed)
    {
        // redirects the client to gateway.
        return result.RedirectToGateway();
    }
    else
    {
        // do something else
    }
}
```

- - - -
## Using the Invoice Builder

Invoice Builder helps you to create and customize an invoice. For example you can let Parbad to generate the tracking number for you.

```csharp
var result = await _parbad.RequestAsync(invoice =>
{
    invoice
        .UseAutoIncrementTrackingNumber()
        .SetAmount(25000)
        .SetCallbackUrl("http://www.mywebsite.com/foo/bar/")
        .UseGateway(Gateways.Mellat);
});
```
To learn more about it see the [Invoice Builder](https://www.google.com) page.

- - - -
## Verify a payment

When clients come back from the gateway then you must verify their payments.
But, where should you do verifying! Remember VERIFY URL in step 1?
So you should inside the Page_Load method of that URL do verifying. (if your project is an ASP.NET MVC project, then you should write the bellow codes in ActionMethod of that URL)

```csharp
var result = await _parbad.VerifyAsync(invoice =>
{
    // You can check your database, whether or not you have still products to sell

    if (!Is_There_Still_Enough_Smartphone_In_Shop(invoice.TrackingNumber))
    {
        invoice.CancelPayment("We have no more smartphones to sell.");
    }
});

if (result.IsSucceed)
{
    // Client paid successfully and you can continue purchase steps.
    // Show the Transaction Code to client.
}
else
{
    // Client didn't pay the invoice for some reasons. You can also see the reason in Message property.
    // So you can mark this payment as a rejected payment.
}
```

All done.


- - - -
## Refunding a payment

```csharp
var result = await _parbad.RefundCompletelyAsync(trackingNumber: 123);

if (result.IsSucceed)
{
    // Operation was successful.
}
else
{
    // Operation failed.
}
```

- - - -
# Configuration

Configuring the Parbad depends on your application.

```csharp
ParbadBuilder.CreateDefaultBuilder()
    //.configuration
    //.configuration
    //.configuration
    .CompatibleForStaticUsage();
```

```csharp
public void ConfigureServices(IServiceCollection services)
{
    services.AddMvc();

    services.AddParbad()
            //.configuration()
            //.configuration()
}           //.configuration()
```

- - - -
### A complete example for ASP.NET WebForms and ASP.NET MVC

```csharp
using Parbad.Builder;

public static class ParbadConfig
{
    public static void Configure()
    {
        ParbadBuilder.CreateDefaultBuilder()
                     .ConfigureOptions(builder =>
                     {
                         builder.ConfigureAutoTrackingNumber(options => options.MinimumValue = 1000);

                         builder.ConfigureMessages(options =>
                         {
                             options.PaymentSucceed = "Payment was successful.";
                         });

                         builder.ConfigureMellat(options =>
                         {
                             options.TerminalId = 123;
                             options.UserName = "MyId";
                             options.UserPassword = "MyPassword";
                         });
                     })
                     .ConfigureHttpContext(builder => builder.UseAspNet())
                     .ConfigureHttpClient(builder => builder.AddHttpClient())
                     .ConfigureStorage(builder => builder.UseInMemoryDatabase("MyDatabase"))
                     .AddVirtualGateway(option => option.GatewayUrl = "Parbad.axd")
                     .CompatibleForStaticUsage();
    }
}
```

To learn more about Configuration see the [Configuration](https://www.google.com) page.

- - - -
### A complete example for ASP.NET CORE

```csharp
using Parbad.Builder;

public class Startup
{
    public void ConfigureServices(IServiceCollection services)
    {
        services.AddMvc();

        services.AddParbad()
                .ConfigureOptions(builder =>
                {
                    builder.ConfigureAutoTrackingNumber(options => options.MinimumValue = 1000);

                    builder.ConfigureMessages(options =>
                    {
                        options.PaymentSucceed = "Payment was successful.";
                    });

                    builder.ConfigureMellat(options =>
                    {
                        options.TerminalId = 123;
                        options.UserName = "MyId";
                        options.UserPassword = "MyPassword";
                    });
                })
                .ConfigureHttpContext(builder => builder.UseAspNetCore())
                .ConfigureHttpClient(builder => builder.AddHttpClient())
                .ConfigureStorage(builder => builder.UseInMemoryDatabase("MyDatabase"))
                .AddVirtualGatewayIfDevelopment();
    }
}
```
To learn more about Configuration see the [Configuration](https://www.google.com) page.

- - - -
### Configuring options using JSON files.

Configuring all options using JSON file:

```csharp
using Parbad.Builder;

public class Startup
{
    public IConfiguration Configuration { get; }

    public void ConfigureServices(IServiceCollection services)
    {
        services.AddMvc();

        services.AddParbad()
                .ConfigureAllOptions(Configuration)
                .ConfigureHttpContext(builder => builder.UseAspNetCore())
                .ConfigureHttpClient(builder => builder.AddHttpClient())
                .ConfigureStorage(builder => builder.UseInMemoryDatabase("MyDatabase"))
                .AddVirtualGatewayIfDevelopment();
    }
}
```

Contents of JSON file (for example: appsettings.json):

```json
{
  "Logging": {
    "LogLevel": {
      "Default": "Warning"
    }
  },
  "Parbad": {
    "Messages": {
      "PaymentSucceed": "Payment was successful.",
      "UnexpectedErrorText": "An unexpected error happened."
    },
    "AutoTrackingNumber": {
      "MinimumValue": 1000
    },
    "Gateways": {
      "IranKish": {
        "MerchantId": "MyMerchantId"
      },
      "Mellat": {
        "TerminalId": 123,
        "UserName": "MyUsername",
        "UserPassword": "MyPassword"
      },
      "Melli": {
        "TerminalId": "MyTerminalID",
        "MerchantId": "MyMerchantID",
        "TerminalKey": "MyTerminalKey"
      },
      "Parsian": {
        "Pin": "12345"
      },
      "Pasargad": {
        "MerchantCode": "MyMerchantCode",
        "TerminalCode": "MyTerminalCode",
        "PrivateKey": "MyPrivateKey"
      },
      "Saman": {
        "MerchantId": "MyMerchantID",
        "Password": "MyPassword"
      }
    }
  }
}
```

* Gateways
* Messages
* Http Context
* Http Client
* Database
* Payment token providers

## Gateways

### Configuring using static data

```csharp
.ConfigureOptions(builder =>
{
    builder.ConfigureMellat(options =>
    {
        options.TerminalId = 123;
        options.UserName = "MyId";
        options.UserPassword = "MyPassword";
    });

    // other gateways...
})
```

- - - -
### Configuring using JSON files

```csharp
.ConfigureOptions(builder =>
{
    builder.ConfigureMellat(Configuration.GetSection("Mellat"));

    // other gateways...
})
```

Contents of JSON file (for example: appsettings.json):

```json
{
  "Logging": {
    "LogLevel": {
      "Default": "Warning"
    }
  },
  "Mellat": {
    "TerminalId": 123,
    "UserName": "MyUsername",
    "UserPassword": "MyPassword"
  }
}
```

[Here](http://www.google.com) you can find a complete JSON content file sample.

- - - -
### Configuring using Options Provider

If you want....

Example:

```csharp
public class MyMellatGatewayOptionsProvider : IMellatGatewayOptionsProvider
{
    private readonly IMyService _myService;

    public MyMellatGatewayOptionsProvider(IMyService myService)
    {
        _myService = myService;
    }

    public void Provide(MellatGatewayOptions options)
    {
        var mellatOptions = _myService.GetMellatOptions();

        options.TerminalId = mellatOptions.TerminalId;
        options.UserName = mellatOptions.UserName;
        options.UserPassword = mellatOptions.UserPassword;
    }
}
```

And then assign the provider like this:

```csharp
.ConfigureOptions(builder =>
{
    builder.ConfigureMellatUsingProvider<MyMellatGatewayOptionsProvider>();

    // or create the instance yourself

    builder.ConfigureMellatUsingProvider(serviceProvider => new MyMellatGatewayOptionsProvider());
})
```

*** Configuring the messages
پس از هر عمل بانکی (پرداخت،‌ تایید و استرداد) یک پیام که بیانگر نتیجه عملیات است، در شی نتیجه به شما داده خواهد شد که این پیام‌ها را می‌توانید به سلیقه خود ویرایش کنید.

```csharp
builder.ConfigureMessages(options =>
{
    options.PaymentSucceed = "Payment was successful.";
});
```

بدیهی است که شما همچنین می‌توانید این مقدار را نادیده گرفته و پیام مورد نظر خود را به کاربر نمایش دهید.

# Configuring the HttpContext

* [Using the default HttpContext](link)
* [Using an implmentation of HttpContext](link)

### Using the default HttpContext.
در این حالت، پرباد از اچ تی تی  فعلی و تعریف شده در اپلیکیشن شما استفاده خواهد کرد.

ASP.NET WebForms and ASP.NET MVC

```csharp
ParbadBuilder.CreateDefaultBuilder()
             .ConfigureHttpContext(builder => builder.UseAspNet())
```
در این حالت، پرباد از اچ کانتکس دیفالت اپلیکیشن شما استفاده خواهد کرد.


ASP.NET CORE

```csharp
services.AddParbad()
        .ConfigureHttpContext(builder => builder.UseAspNetCore())
```
در این حالت، پرباد از اچ کانتکس اکسسور دیفالت اپلیکیشن شما استفاده خواهد کرد.


### Using an implementation of HttpContext:

اگر قصد دارید شی اچ تی  را خودتان تعریف کنید (مانند حالت‌ تست) میتوانید به روش زیر عمل کنید:

ASP.NET WebForms and ASP.NET MVC

```csharp
ParbadBuilder.CreateDefaultBuilder()
             .ConfigureHttpContext(builder => builder.UseAspNet<MyHttpContext>())
```

یا:

```csharp
ParbadBuilder.CreateDefaultBuilder()
             .ConfigureHttpContext(builder => builder.UseAspNet(serviceProvider => new MyHttpContext()))
```

ASP.NET CORE

```csharp
services.AddParbad()
        .ConfigureHttpContext(builder => builder.UseAspNetCore<MyHttpContext>())
```

یا:

```csharp
services.AddParbad()
        .ConfigureHttpContext(builder => builder.UseAspNetCore(serviceProvider => new MyHttpContext()))
```

# Configuring the HttpClient
پرباد برای ارسال و دریافت اطلاعات با درگاه‌های بانکی نیاز به اچ تی دارد.

* [Using a default HttpClient](link)
* [Using a pre-configured HttpClient](link)
* [Using a proxy](link)

### Using a default HttpClient
در این حالت یک اچ تی با تنظیمات عادی به پرباد معرفی خواهد شد

```csharp
.ConfigureHttpClient(builder => builder.AddHttpClient())
```

### Using a pre-configured HttpClient
در این حالت شما می‌توانید اچ تی را مطابق میل خود تنظیم کنید و به پرباد معرفی کنید.

```csharp
.ConfigureHttpClient(builder => builder.AddHttpClient(client =>
{
    client.Timeout = TimeSpan.FromSeconds(30);
    // other configurations
}))
```

### Using a proxy
در صورتیکه در زمان حال و یا آینده درگاه‌های بانکی فقط به آی پی های داخل ایران سرویس دهی کنند و سرور شما بنا به دلایلی در خارج از ایران باشد، شما نیاز به استفاده از یک پروکسی سرور دارید.
در نتیجه پرباد درخواست‌ها را توسط پروکسی سرور معرفی شده، به درگاه‌های بانکی ارسال خواهد کرد.

```csharp
.ConfigureHttpClient(builder => builder.AddHttpClient(client =>
{

}, handler =>
{
    // Set your Proxy like this:
    handler.Proxy = new MyWebProxy()
}))
```

# Database

پرباد اطلاعات و تراکنش‌های بانکی را در پایگاه داده ذخیره میکند. تکنولوژی به کار رفته در پرباد انتیتی فریم ورک کور می‌باشد.
در نتیجه به شما این قابلیت را خواهد داد تا از طیف گسترده و شناخته شده‌ای از پایگاه‌های داده استفاده کنید

* SQL Server
* MySql
* Sqlite
* PostgreSQL
* Oracle
* InMemory (For test purposes)

همچنین، تنظیم پایگاه داده در پرباد نیز به انتیتی فریم ورک سپرده شده است. بنابراین شما به راحتی هر یک از پایگاه‌ داده‌های مورد نظر خود را فقط با نصب نوگت پکیج مربوطه می‌توانید در اختیار داشته باشید.

از میان پایگاه‌های داده معرفی شده در بالا اس کیو ال و این مموری به صورت پیش فرض نصب شده هستند.

نمونه کد تنظیم پایگاه داده:

SQL Server:
```csharp
.ConfigureStorage(builder => builder.UseSqlServer("MyConnectionString"))
```

InMemory:
```csharp
.ConfigureStorage(builder => builder.UseInMemoryDatabase("JustADatabaseName"))
```

مثال نحوه نصب اس کیو لایت
Sqlite
```
PM> Install-Package Microsoft.EntityFrameworkCore.Sqlite
```

برای اطلاعات بیشتر در مورد پایگاه‌های داده پشتیبانی شده و نحوه نصب آن‌ها، به لینک زیر مراجعه کنید:
[Entityframework Core providers](https://docs.microsoft.com/en-us/ef/core/providers/)

# Using the InvoiceBuilder

اینویس بیلدر به شما این قابلیت را می‌دهد تا شئ صورت حساب جهت پرداخت را به صورت سفارشی ساخته و تنظیم کنید.


### تولید کد پیگیری به صورت خودکار و افزایشی (روش پیشنهاد شده)

در این روش به صورت خودکار، یک کد پیگیری جدید ایجاد می‌شود که یک واحد از بزرگترین کد تولید شده قبلی بیشتر است.
شما همچنین می‌توانید کوچکترین عدد برای شروع تولید را در پارامتر متد وارد کرده و یا در قسمت تنظیمات پَرباد معرفی کنید.

```csharp
var result = await _parbad.RequestAsync(invoice =>
{
    invoice
        .UseAutoIncrementTrackingNumber()
});
```

### تولید کد پیگیری به صورت خودکار و تصادفی
در این روش، به صورت تصادفی یک عدد در محدوده اینت 64 تولید خواهد شد.

```csharp
var result = await _parbad.RequestAsync(invoice =>
{
    invoice
        .UseAutoRandomTrackingNumber()
});
```

### تولید کد پیگیری به روش مورد نظر شما

ابتدا کلاس ایجاد کننده کد پیگیری خود را به صورت زیر پیاده‌سازی کنید.

لازم به ذکر است که شما همچنین می‌توانید از تزریق وابستگی در سازنده کلاس خود استفاده کنید.

```csharp
public class MyTrackingNumberProvider : ITrackingNumberProvider
{
    public Task<long> ProvideAsync(CancellationToken cancellationToken = default)
    {
        // پیاده‌سازی در اینجا
    }
}
```

و در نهایت کلاس خود را در هنگام ایجاد صورت حساب به شکل زیر استفاده کنید:

```csharp
var result = await _parbad.RequestAsync(invoice =>
{
    invoice
        .SetTrackingNumberProvider<MyTrackingNumberProvider>()
});
```

یا

```csharp
var result = await _parbad.RequestAsync(invoice =>
{
    invoice
        .SetTrackingNumberProvider(serviceProvider => new MyTrackingNumberProvider())
});
```

# Using the Virtual Gateway
در صورتیکه نیاز به یک شبیه ساز درگاه پرداخت دارید تا عملیات خرید و پرداخت را در اپلیکیشن خود پیاده‌سازی کنید، می‌توانید از درگاه مجازی پَرباد استفاده کنید.

### ASP.NET WebForms and ASP.NET MVC
