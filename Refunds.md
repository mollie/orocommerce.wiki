If Mollie is used as a payment method `Generate Payment Link` and `Refund` buttons will be displayed on the order view in the admin section.

## Making a refund

By clicking on the `Refund` button, a popup will be shown. If orders API is used, the `Order line refund` tab will be displayed along with a payment refund.

![mollie-refund](https://user-images.githubusercontent.com/6854736/109294408-6ba88600-782d-11eb-8fbf-bf30de8a5945.png)

Otherwise, only a `Payment refund` will be shown.

![mollie-refund-2](https://user-images.githubusercontent.com/6854736/109295416-02297700-782f-11eb-93eb-bb77c038f7a6.png)

If an order cannot be refunded (the total value is already refunded, or order is not in a refundable state on Mollie), the submit button will not be shown, the popup form will be in a read-only state and the message will be displayed.