Here you can see the specific functions of each gateway.

Gateways:
- [Mellat](#mellat)
- [ZarinPal](#zarinpal)
- [Pay.ir](#payir)
- [Sepehr](#sepehr)
- [YekPay](#yekpay)
- [PayPing](#payping)

# Mellat
### Cumulative Dynamic Payment Request

Use the [Invoice Builder](https://github.com/Sina-Soltani/Parbad/wiki/Invoice-Builder) to create an invoice and then use the _AddMellatCumulativeAccount_ method for using Cumulative Dynamic Payment Request.

Sample:
```csharp
var result = _onlinePayment.Request(invoice =>
{
   invoice
       //other info...
       .SetAmount(50000)
       .AddMellatCumulativeAccount(<SUB SERVICE ID>, <AMOUNT>);
});
```

**Note**: Maximum 10 accounts can be added.

**Note**: You don't need to specify the Mellat Gateway by using the _UseGateway_ method. It will be done for you automatically.

# ZarinPal

### Configuration

```c#
.ConfigureGateways(gateways =>
{
    gateways
        .AddZarinPal()
        .WithAccounts(accounts =>
        {
            accounts.AddInMemory(account =>
            {
                account.MerchantId = "<Your ID>";
                account.IsSandbox = true | false;
            });
        });
})
```
Note: MerchantID is not important if the Sandbox mode is true.


### Making a request

```c#
var result = _onlinePayment.RequestAsync(invoice => 
{
   invoice
      .  // other invoice info
      .SetZarinPalData("<Description>");
})
```

# Pay.ir
### Getting the additional data
To get the FactorNumber, Mobile, Description and CardNumber do like so:

```c#
var verifyResult = await _onlinePayment.VerifyAsync(invoice);

var additionalData = verifyResult.GetPayIrAdditionalData();
```

# Sepehr
### Getting the additional data
To get the TraceNumber, DigitalReceipt, RRN and CardNumber do like so:

```c#
var verifyResult = await _onlinePayment.VerifyAsync(invoice);

var additionalData = verifyResult.GetSepehrAdditionalData();
```

# YekPay
### Using the YekPay Gateway
```csharp
var result = _onlinePayment.Request(invoice =>
{
    invoice
          .SetYekPayData(yekPay => 
          {
             // payment details go here...
          });
});
```

# PayPing
### Using the PayPing Gateway
```csharp
var result = _onlinePayment.Request(invoice =>
{
    invoice
          .SetPayPingData(payPing => 
          {
             // optional
          });
});
```