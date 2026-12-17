# Credit Card Entry

> [!CAUTION]
> **Demo only. Do not use this xApp to collect real card data.**
> It sends the full card number, expiry date and security code (CVV) in clear text to the Flow, in `input.data._cognigy._app.payload`.
> From there the data can end up in input logs, conversation history, transcripts, analytics and LLM prompts.
> PCI DSS forbids storing the CVV after authorization, and this xApp would bring your Cognigy project into PCI DSS scope.
>
> To take real payments, use a payment provider's hosted fields, for example the [Stripe Payment](../stripe-payment/) xApp, or Cognigy Secure Forms.
> With provider-hosted fields, raw card data goes directly to the payment provider. Cognigy Secure Forms instead collects and temporarily stores it in the separate Cognigy PCI Vault.

This xApp shows a credit card entry form, as a UI demo.

The following data is sent to the `{{input.data}}` object (placeholder values):

```json
{ 
    "_cognigy": {
      "_app": {
        "type": "submit",
        "payload": {
          "name": "Jane Doe",
          "cardnumber": "XXXX XXXX XXXX 1234",
          "expirationdate": "MM/YY",
          "securitycode": "XXX"
        }
      }
    }
}
```

