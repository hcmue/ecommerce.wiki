Base on the tutorial at https://github.com/paypal/PayPal-NET-SDK/tree/2.0-beta I summary some points need to do:

## 1. Install Nuget package
`$ dotnet add package PayPal -v 2.0.0-rc2`
or Open **Manage Nuget package** in Visual Studio, search and install **Paypal**

## 2. Creating a Payment
### 2.1 Insert library
```cs
using System.Linq;
using PayPal.Core;
using PayPal.Payment;
```

### 2.2 Setup payment config
```cs
            var environment = new SandboxEnvironment(ClientAppId, SecretKey);
            var client = new PayPalHttpClient(environment);

            #region Create payment (just example)
            var itemList = new ItemList()
            {
                Items = new List<Item>()
            };
            var total = myCart.Sum(p => p.Total);
            foreach (var item in myCart)
            {
                itemList.Items.Add(new Item()
                {
                    Name = item.ProductName,
                    Currency = "USD",
                    Price = item.UnitPrice.ToString(),
                    Quantity = item.Quantity.ToString(),
                    Sku = "sku",
                    Tax = "0"
                });
            }
            #endregion

            var payment = new Payment()
            {
                Intent = "sale",
                Transactions = new List<Transaction>()
                {
                    new Transaction()
                    {
                        Amount = new Amount()
                        {
                            Total = total.ToString(),
                            Currency = "USD",
                            Details = new AmountDetails
                            {
                                Tax = "0",
                                Shipping = "0",
                                Subtotal = total.ToString()
                            }
                        },
                        ItemList = itemList,
                        Description = "Invoice #001",
                        InvoiceNumber = "INV0001"
                    }
                },
                RedirectUrls = new RedirectUrls()
                {
                    CancelUrl = "/Paypal/CheckoutFail",
                    ReturnUrl = "/Paypal/CheckoutSuccess"
                },
                Payer = new Payer()
                {
                    PaymentMethod = "paypal"
                }
            };
```
* ClientAppId, SecretKey: config of Paypal Application
* RedirectUrls: define URL of some actions to handle payment results.

### 2.3 Process payment
```cs
            PaymentCreateRequest request = new PaymentCreateRequest();
            request.RequestBody(payment);

            try
            {
                var response = await client.Execute(request);
                var statusCode = response.StatusCode;
                Payment result = response.Result<Payment>();

                var links = result.Links.GetEnumerator();
                string paypalRedirectUrl = null;
                while (links.MoveNext())
                {
                    LinkDescriptionObject lnk = links.Current;
                    if (lnk.Rel.ToLower().Trim().Equals("approval_url"))
                    {
                        //saving the payapalredirect URL to which user will be redirected for payment  
                        paypalRedirectUrl = lnk.Href;
                    }
                }

                return Redirect(paypalRedirectUrl);
            }
            catch (HttpException httpException)
            {
                var statusCode = httpException.StatusCode;
                var debugId = httpException.Headers.GetValues("PayPal-Debug-Id").FirstOrDefault();

                //Process when Checkout with Paypal fails
                return Redirect("/Paypal/CheckoutFail");
            }
```