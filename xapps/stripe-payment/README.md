# Stripe Payment

> [!CAUTION]
> **Demo only. Before you use this xApp in production, verify the payment on the server side.**
> The payment result reaches the Flow from the end user's browser. An end user can change it, for example with the browser developer tools, and submit `"status": "succeeded"` without paying.
> Never decide whether an order, booking or service is paid from `input.data._cognigy._app.payload`. See [Verify the payment](#verify-the-payment).

This xApp displays a Stripe Payment component that processes a valid payment behind the scenes without sharing sensitive information with Cognigy.AI. As soon as the payment was successfull, Cognigy.AI receives the payment intent object.

**Requirements:**

One must have a Stripe account with a valid public key. More information about this can be found here:
- [Stripe API Authentication](https://docs.stripe.com/api/authentication)

Moreover, the [Stripe Extension](https://www.cognigy.com/platform/cognigy-marketplace#/extension/stripe) must be installed in order to create a Payment Intent that is used within the xApp. Hence, the xApp uses the `amount`, `currency` and `client_secret` of the current user's payment intent in order to provide available payment options.

**Example:**

<img src="./docs/example.png" width="200">


The user can see the currently available payment options based on their payment intent. Every payment field, such as the credit card details, are populated by Stripe automatically and independently from Cognigy.AI. By clicking on the "PAY" button, the Stripe API is used to fulfill the payment:

```json
{
 "data": {
    "_cognigy": {
      "_app": {
        "type": "submit",
        "payload": {
          "paymentIntent": {
            "id": "...",
            "object": "payment_intent",
            "amount": 200,
            "amount_details": {
              "tip": {}
            },
            "automatic_payment_methods": {
              "allow_redirects": "always",
              "enabled": true
            },
            "canceled_at": null,
            "cancellation_reason": null,
            "capture_method": "automatic",
            "client_secret": "...",
            "confirmation_method": "automatic",
            "created": 123,
            "currency": "eur",
            "description": null,
            "last_payment_error": null,
            "livemode": false,
            "next_action": null,
            "payment_method": "...",
            "payment_method_configuration_details": {
              "id": "...",
              "parent": null
            },
            "payment_method_types": [
              "card",
              "bancontact",
              "eps",
              "giropay",
              "ideal",
              "link"
            ],
            "processing": null,
            "receipt_email": null,
            "setup_future_usage": null,
            "shipping": null,
            "source": null,
            "status": "succeeded"
          }
        }
      }
    }
}
```

In a demo, you can use the `status` right after the xApp returns to tell the user the result, for example with a [Lookup](https://docs.cognigy.com/ai/flow-nodes/logic/lookup/) Flow Node on `input.data._cognigy._app.payload.paymentIntent.status`:

<img src="./docs/paymentIntentStatusHandling.png" width="400">

## Verify the payment

The payload comes from the end user's browser and can be faked. Treat it only as a signal to check the payment yourself:

1. When the Flow creates the Payment Intent, store its `id`, `amount` and `currency`, for example in the Context.
2. After the xApp returns, retrieve that Payment Intent from Stripe on the server side. Use the Stripe Extension, or an HTTP Request Node with your **secret** key to `GET https://api.stripe.com/v1/payment_intents/{id}`. Use the `id` you stored, not the one from the payload.
3. Accept the payment only if `status` is `succeeded` and `amount` and `currency` match the stored values.

Better still, drive fulfilment from a [Stripe webhook](https://docs.stripe.com/webhooks) (`payment_intent.succeeded`) rather than from the conversation.

For testing, one can use the official testing cards from Stripe: https://docs.stripe.com/testing 
