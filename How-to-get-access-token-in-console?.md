In order to access Google Spreadsheets API with OAuth 2 authentication you have to provide access token. There are several python libraries for dealing with OAuth. Most prominent so far are [python-oauth2](https://github.com/simplegeo/python-oauth2) and [rauth](https://github.com/litl/rauth).

But what if you just need an access token on your local machine? I've compiled a how-to and a handy script out of python code snippets scattered across official [Google OAuth python guide](https://developers.google.com/api-client-library/python/guide/aaa_oauth) and I'd like to share it.

1. If you haven't done this already, go to [Google API Console](https://code.google.com/apis/console) and register a new API project.

1. After the project has been registered go to _Services_ section and turn on _Drive API_ switch. This will enable you access to Spreadsheets and Documents.

1. Navigate to _API Access_ section and hit _Create an OAuth 2.0 client ID_ button. Fill up your details in a form, select _Web Application_ radio button and set up URLs (click more options). Your Client ID settings should look as following:

