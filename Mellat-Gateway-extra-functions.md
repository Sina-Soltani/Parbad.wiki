# Mellat Gateway extra functions

Cummul

```csharp
var result = await _onlinePayment.RequestAsync(invoice =>
            {
                invoice
                    .UseAutoIncrementTrackingNumber()
                    .SetAmount(50000)
                    .SetCallbackUrl("http://www.mywebsite.com/foo/bar/")
                    .AddMellatCumulativeAccount(subServiceId: 330, amount: 20000, payerId: 22)
                    .AddMellatCumulativeAccount(subServiceId: 333, amount: 30000);
            });
```

The total amount of added accounts must be equal to the invoice amount.