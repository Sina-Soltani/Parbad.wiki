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

### Making a request

```c#
var result = _onlinePayment.RequestAsync(invoice => 
{
   invoice.UseZarinPal("<Description>");
})
```