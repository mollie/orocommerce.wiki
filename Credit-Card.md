- [Credit Card](#credit-card)
- [Mollie Components](#mollie-components)

The credit card is probably one of the easiest and most commonly used payment methods.
Using this payment method doesn't require a lot of configuration.

Still, it's possible to use it in 2 different ways.

### Credit Card

If you do not have enabled the "Mollie Components", Mollie will automatically redirect the customer to the external Mollie payment page, where that customer will enter the credit card data.

The shop does not know anything about the data.

Use this as a simple plug-and-play solution to provide credit card payments.

### Mollie Components

If you don't want to redirect your customer to an external page to enter the credit card data, you can also show that option directly in your shop.

Enable the "Mollie Components" in the credit card payment method configuration and clear shop caches.

Now the payment selection page during the checkout process will show a form to enter data when a credit card is selected.

![image](https://user-images.githubusercontent.com/20204230/109658829-51d9ac80-7b67-11eb-8806-b76bc9dd00d9.png)

Validation will happen immediately when the customer tries to submit the credit card payment method.

* If everything succeeds, the Mollie plugin will automatically use the entered credit card when the customer places his order.
* If the data is somehow gone, missing, or invalid, the default payment page of Mollie will be shown, where he can add the credit card data one more time.