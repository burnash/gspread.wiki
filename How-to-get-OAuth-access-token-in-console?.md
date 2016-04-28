In order to access Google Spreadsheets API with OAuth 2 authentication you have to provide access token. There are several python libraries for dealing with OAuth. Most prominent so far are [python-oauth2](https://github.com/simplegeo/python-oauth2) and [rauth](https://github.com/litl/rauth).

But what if you just need an access token on your local machine? I've compiled a how-to and a handy script out of python code snippets scattered across official [Google OAuth python guide](https://developers.google.com/api-client-library/python/guide/aaa_oauth) and I'd like to share it.

1. If you haven't done this already, go to [Google API Console](https://code.google.com/apis/console) and register a new API project.

1. After the project has been registered go to _Services_ section and turn on _Drive API_ switch. This will enable you access to Spreadsheets and Documents.

1. Navigate to _API Access_ section and hit _Create an OAuth 2.0 client ID_ button. Fill up your details in a form, select _Web Application_ radio button and set up all URLs to `http://localhost:8080` (click _more options_). Your Client ID settings should look as following:

  ![Google API Console: Client ID](http://i.imgur.com/Xhkpb37.png)

1. Get a Python script from gist: https://gist.github.com/burnash/6771295 and save it as `get_oauth2_token.py` somewhere on your local path.

1. Open it with your editor.

1. Replace `CLIENT_ID` and `CLIENT_SECRET` with your data from Google API Console (see red arrows on the screenshot).

1. Install dependencies:

  ```sh
  $ pip install python-gflags oauth2client
  ```

>May require to downgrade to `pip install oauth2client==1.4.12` to avoid `import run` module error from oauth2client package.

1. Run the script:

  ```sh
  $ python get_oauth2_token.py
  ```

1. Your default browser will open up a page with authentication prompt. 
  ![Browser Window: Request for Permission](http://i.imgur.com/4q9WvLo.png)

  Upon your successful sign up the page will redirect you to `http://localhost:8080` with a text "The authentication flow has completed."

  ![Browser Window: Success status](http://i.imgur.com/2L1Pmjl.png)

1. You get your access token as an output in a console:

  ```
  Your browser has been opened to visit:

    https://accounts.google.com/o/oauth2/auth?scope=https%3A%2F%2Fspreadsheets.google.com%2Ffeeds+https%3A%2F%2Fdocs.google.com%2Ffeeds&redirect_uri=http%3A%2F%2Flocalhost%3A8080%2F&response_type=code&client_id=1.apps.googleusercontent.com&access_type=offline

  If your browser is on a different machine then exit and re-run this application with the command-line parameter

  --noauth_local_webserver

  Authentication successful.
  access_token: ma29.AHES6ZTtHMjvGinGzdXXte4XPGSRsVuLpNPTzWB_lZpY7MJjHehAyA
  ```