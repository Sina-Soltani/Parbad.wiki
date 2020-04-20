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
      .UseZarinPal("<Description>");
})
```