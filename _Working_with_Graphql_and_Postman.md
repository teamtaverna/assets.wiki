Working with GRAPHQL CRUD can be a bit tricky if you cannot see what it is you're doing. Thankfully we've got the great POSTMAN client.

One important thing to note is that GRAPHQL treats everything as a post request. And because best practices require authenticated POST requests, all queries would need a token.

Generating your token 
There are two ways to go about this

1. * GO to localhost:8000/admin 
   * Login with your super user account
   * Select API Keys
   * On the next view, i.e. `admin/api/api_key` click on the gray “Add API key“ button on the right
   * make sure to add your super user account to the generated token as owner
   * click save

2. * Fire up POSTMAN
   * Start up the server.
   * Send a POST request to `localhost:8000/api/api_key` authenticating with Basic Auth (username & password of a *superuser*). 
   * `api_key` should be sent in the response.

In all requests, make sure you then set in your headers 
X-TavernaToken: token


