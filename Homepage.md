The homepage allows the user to log in with Vercel, there is a plan to add more login buttons here later. 

## Vercel

The Vercel button links to the endpoint documented [here](https://vercel.com/docs/api#endpoints/oauth2), it requires a Vercel Integration which you can create [here](https://vercel.com/dashboard/integrations/console). First the ID is passed to the login screen, a code is then received, which can be turned into an access token.

Note that the process of turning the code into an access token requires the application secret, and so is handled on the server side. So if setting up this application for yourself you will have to run a server. 