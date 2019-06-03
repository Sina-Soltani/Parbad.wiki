# Mellat Gateway extra functions

### Cumulative Dynamic Payment Request

```csharp
var result = await _onlinePayment.RequestAsync(invoice =>
{
   invoice
       //other info...
       .SetAmount(50000)
       .AddMellatCumulativeAccount(subServiceId: 330, amount: 20000, payerId: 22)
       .AddMellatCumulativeAccount(subServiceId: 333, amount: 30000);
});
```

**Note**: Maximum 10 accounts can be added.