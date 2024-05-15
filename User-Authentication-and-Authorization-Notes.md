inspired by [this sample project](https://github.com/JacobSNGoodwin/memrizr/tree/master)

## Reddit comment:

### Create credentials from google cloud console.

- On the client (react app) using gsi client (https://developers.google.com/identity/gsi/web/guides/overview) render "Sign in with Google" button and using the js callback from the client library you will get back id token once user logs in.

- Make a request to your own backend (POST /auth or /login, it doesn't matter) to verify the id token using "google.golang.org/api/idtoken"

- The result from verifying the id token is payload with Subject (unique id) and email, name, picture etc.... Use this data to upsert the user into your database.

- Generate a jwt token using jwt-go package. The token can contain claims with the data from above. Send back the jwt token to the client.

- The client then stores the jwt token in local storage or session storage. You can also store it in a http only cookie. Client uses that token with all authenticated requests in header Authorization: Bearer <token>.

### Authorization:

- When user refreshes the page, the react app checks if there is a token in local storage. If there is it proceeds as normal. If any of the future requests fail because of 401 Unauthorized you redirect user to login page.

- The token is sent with all authenticated requests. In your backend create a middleware and use it for all protected routes. The middleware should parse the jwt token and using Context.context add any data that will be required to implement authorization (user id, role, permissions etc...) into http request context. Then you can use that data from parsed token in your route handlers to implement permission checks.
