# Auth0 (Authentication)

[Auth0](https://auth0.com) is the authentication library and identity management platform used by this application.

Here's how it works:
1. A user clicks "Sign In"
2. They're redirected to `auth.heirloom.shop`, which is really an Auth0 server
3. They're shown a custom branded page on which they can do the following
* Sign up with an email/password combination
* Sign in with an existing account
* Sign in with a third party app (currently just Google - Apple requires a $99 developer program membership)
4. They're redirected to the application with an access token
5. This access token is attached to subsequent API requests and validated on the server

Authentication and user account management are entirely handled by Auth0. The application simply sends users to the Auth0 login/signup page and identifies them with the resulting access tokens.

# Stripe (Payments)

# Google Maps