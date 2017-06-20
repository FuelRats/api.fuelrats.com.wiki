You need to create an OAuth Client, manually once send a POST to /clients with 
``
{ name: "fuelrats.com" }
``
 in the body,
make sure to save the id and secret key you get back as the secret key is NOT recoverable     
   
   
## How to login   
   
**Endpoint:** /oauth2/token   
**Method:** /POST    
   
You need to HTTP basic auth to this endpoint with your client id as the username and your client secret as the password,
this is why the login needs to be done server side as **someone could impersonate fuelrats.com if they found the secret key in client side js**   
   
in the body of the request you need the following details
``
grant_type=password&username=USER_EMAIL_HERE&password=USER_PASSWORD_HERE
``   
As part of the OAuth2 spec this request must be sent as application/x-www-form-urlencoded, I know. it sucks.
   
If authentication is successful you will get a response like this   
``
{
  "access_token":"20786d0210664e2aaa75f7a75213390fd47e5be74022853750d0220afa39a688",
  "token_type":"Bearer"
}
``
  
This access token can be used instead of a cookie in all future requests, it must be sent as an Authorization header in the following format:   
  
``
Authorization: Bearer 20786d0210664e2aaa75f7a75213390fd47e5be74022853750d0220afa39a688
``



