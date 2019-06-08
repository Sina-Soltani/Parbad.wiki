### Cumulative Dynamic Payment Request

Use the [Invoice Builder](https://github.com/Sina-Soltani/Parbad/wiki/Invoice-Builder) to create an invoice and then use the _AddMellatCumulativeAccount_ method for using Cumulative Dynamic Payment Request.

Sample:
```csharp
var result = _onlinePayment.Request(invoice =>
{
   invoice
       //other info...
       .SetAmount(50000)
       .AddMellatCumulativeAccount(subServiceId: 330, amount: 20000, payerId: 22)
       .AddMellatCumulativeAccount(subServiceId: 333, amount: 30000);
});
```

**Note**: Maximum 10 accounts can be added.

**Note**: You don't need to specify the Mellat Gateway by using the _UseGateway_ method. It will be done for you automatically.