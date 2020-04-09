### Getting the additional data
To get the FactorNumber, Mobile, Description and CardNumber do like so:

```c#
var verifyResult = await _onlinePayment.VerifyAsync(invoice);

var additionalData = verifyResult.GetPayIrAdditionalData();
```