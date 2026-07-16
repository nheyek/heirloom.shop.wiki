# Auth0 (Authentication)

[Auth0](https://auth0.com) is the authentication library and identity management platform used by this application.

Here's how it works:
1. A user clicks "Sign In"
2. They're redirected to `auth.heirloom.shop`, which is really an Auth0 server
    * Handled by Auth0 provider
3. They're shown a custom branded page on which they can do the following:
    * Sign up with an email/password combination
    * Sign in with an existing account
    * Sign in with a third party app
        * Google
        * Apple (Not yet active - requires a $99 developer program membership)
4. They're redirected to the application with an access token
    * Auth0 provider makes access token available via `useAuth0()`
5. Access token is attached to subsequent API requests and validated on the server
    * `useApiClient()` abstracts refreshing token, redirecting to login when necessary, etc.

**Note** Authentication and user accounts are entirely managed by Auth0. The application simply sends users to the Auth0 login/signup page and identifies them with the resulting access tokens (by email address).

## Environments

Currently only a development tenant exists, and it's set on a free plan. In order to create a production tenant, it's necessary to [upgrade the plan](https://accounts.auth0.com/teams/team-wepa7pv/settings?tab=subscription).

# Stripe (Payments)

[Stripe](https://stripe.com) is the payments platform used by this application. It is used for both the collection of payment at checkout from the user and the corresponding payout to sellers.

## Checkout
1. A user visits the website, and the Stripe front-end library is immediately loaded and made available via `StripeProvider`.
2. A user proceeds to checkout, where a Stripe `PaymentElement` is rendered with custom styling to match the application UI.
3. A user clicks "Pay Now". Once shipping address and `PaymentElement` validation completes successfully, the application API `/submitOrder` endpoint is called.
4. The back-end calculates the order subtotal, shipping, and sales tax, and creates a [payment intent](https://docs.stripe.com/api/payment_intents) with the order total. This entity exists on Stripe's servers. Stripe provides a temporary `client_secret` for it, which is passed to the front-end in the `/submitOrder` response body.
5. The front-end invokes the Stripe library's `confirmPayment()` with this `client_secret` and contents of the Stripe `PaymentElement`.
6. Upon success, the Stripe webhook for `payment_intent.succeeded` is triggered and handled by the application API, where the database entity representing the new order is updated to reflect this.
7. The front-end polls the API to check for the `PAYMENT_SUCCEEDED` updated status on the order, at which point a confirmation message is shown to the user

## Next steps: Payouts
Upon successful payment, funds are sent to the Heirloom Stripe account. But they need to be transferred (sans processing fee and Heirloom commission) to the seller's account.

If checkout always included a single seller, this could be done within the payment intent:
```
stripe.paymentIntents.create({
  amount: 10000,
  currency: 'usd',
  application_fee_amount: 500, // Heirloom commission (5%)
  transfer_data: {
    destination: seller.stripeAccountId
  },
});
```
However, since multiple sellers might be included in a single checkout, it's necessary to make individual transfers from the payment intent to each seller:
```
const paymentIntent = await stripe.paymentIntents.create({
  amount: 10000, // $100.00
  currency: 'usd',
});

await stripe.transfers.create({
  amount: 4500, // $45.00
  currency: 'usd',
  destination: sellerA.stripeAccountId,
  source_transaction: paymentIntent.latest_charge,
});

await stripe.transfers.create({
  amount: 4000, // $40.00
  currency: 'usd',
  destination: sellerB.stripeAccountId,
  source_transaction: paymentIntent.latest_charge,
});
```

In order to make this possible, [Stripe Connect](https://docs.stripe.com/connect/accounts) must be established on the Heirloom account and seller onboarding must be implemented.

## Environments
Only a Stripe "sandbox" environment currently exists, and is usable on local and development instances with test credit cards. The "Stripe Assistant" makes testing easy on these environments (this can be disabled in the `developerTools` block of the `loadStripe()` config).

A production Stripe account is possible only after an LLC is formed, a business bank account is created, and a live version of heirloom.shop is published with basic required information (terms of service, etc.).

# Google Maps

The application uses two Google Maps services to improve the checkout user experience and enforce address validity.

## Address Autocomplete

When a user types in the "address" field at checkout, the Google Maps [Places API](https://developers.google.com/maps/documentation/javascript/place) is called with the entered text and suggestions are presented to the user in a menu below the field. Clicking a menu option populates the address, city, state, and zip code fields.

The way this works in React apps is awkward. The new Places API is still half-baked on the JS SDK side. `useLoadScript` from the `@react-google-maps/api` package is used to make `google.maps.places.AutocompleteSuggestion.fetchAutocompleteSuggestions` available to invoke in the change handler.

## Address validation

When a user clicks "pay now", and all required address fields are nonempty with valid formatting, the Google Maps address validation API is called to ensure that the address is "deliverable", according to USPS.

The API endpoint used here is `addressvalidation.googleapis.com/v1:validateAddress`. This is simply called as fetch request, as there is no SDK for address validation.

## API key and limits

Unlike API keys for auth/identity and payments integrations, the Google Maps API key is not secret - it's passed to the browser in the front-end bundle. This is standard practice, but it means certain precautions must be taken.

* The key is restricted to the two required services - autocomplete and address validation. API requests to any other endpoints will return a 403.
* In the future, there will be two keys - one for local development and one for hosted environments. The local development key will be kept secret, and the other key will have a referrer restriction to the application URL so it cannot be used outside of the application.

# Resend

[Resend](https://resend.com) is the transactional email service used by this application. It is used to send order confirmation emails to customers after a successful payment, and error alert emails to the engineering team.

## How it works

Email sending is encapsulated in `server/src/services/emailer.service.ts`. The service wraps the `resend` npm package and exposes a single `sendEmail()` function. All emails are sent from `support@heirloom.shop`.

`sendEmail()` is **fire-and-forget** — it returns `void` and handles failures internally via a `.catch()` that logs to the console. No caller needs to `await` it or handle a rejected promise.

In non-production environments, the subject line is automatically prefixed with the current `NODE_ENV` in all-caps (e.g. `[DEVELOPMENT] Order Confirmation`) to make it easy to identify test emails.

## Email templates

Email templates live in `server/src/emailTemplates/` as TypeScript functions that return a plain-text string. Each template takes a typed params object and uses a template literal to compose the message body.

| Template | File | Recipient |
|---|---|---|
| Order confirmation | `orderConfirmation.ts` | Customer email on file |
| Error alert | `errorAlert.ts` | `errors@heirloom.shop` |

Templates are called at the send site and their output is passed directly as the `text` field to `sendEmail()`.

## Environments

Only a single Resend account/API key is in use — emails sent from local and development environments are distinguished by the subject prefix described above, not by a separate account or domain.