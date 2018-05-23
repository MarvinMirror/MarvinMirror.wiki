# Log in to Google Cloud Console

For using Google Cloud APIs (in our project we used it for speech recognition and for sending pictures by email) you'll need to sign up to https://cloud.google.com/ with your Google credentials.


If you are doing it for the first time you'll see something like this:

<img src="/MarvinMirror/MarvinMirror/wiki/images/google/sign_up.png" width="400px" height="200px">


Follow the instructions for TRY IT FOR FREE ($300 for 12 month for trying any Google API feature is pretty cool:). And do not forget to change Account type to Individual while filling the form.

:exclamation: Remember, you'll need to have creadit card ready :exclamation:

At the end you'll see something like this: 

<img src="/MarvinMirror/MarvinMirror/wiki/images/google/free.png" width="300px" height="150x">

# Getting Speech API key

###### 1) Create a new project. 
Click on the drop-down Project menu.

<img src="/MarvinMirror/MarvinMirror/wiki/images/google/project_1.png" width="300px" height="150x">

And then add a new one with self_explanatory name.

<img src="/MarvinMirror/MarvinMirror/wiki/images/google/project_2.png" width="300px" height="150x">

<img src="/MarvinMirror/MarvinMirror/wiki/images/google/project_3.png" width="250px" height="150x">

It'll take for about a minute to appear on your Project list. 

So change your project from 'My First Project' to the newly created one.

You'll see Console Panel.

Next stop is APIs & Services Console. 

<img src="/MarvinMirror/MarvinMirror/wiki/images/google/console_screen.png" width="250px" height="150x">

###### 2) Enable Speech API

To enable or choose APIs for your click on 'Library' or 'Enable APIs and services'

<img src="/MarvinMirror/MarvinMirror/wiki/images/google/api_console.png" width="250px" height="150x">

Type 'Speech' in a search box. And then choose 'Cloud Speech API' and click on the Enable button.

<img src="/MarvinMirror/MarvinMirror/wiki/images/google/library.png" width="250px" height="150x">

After enabling it you'll be able to finally get the key.

<img src="/MarvinMirror/MarvinMirror/wiki/images/google/speech_api.png" width="250px" height="150x">

You'll be forwarded automatically to the API & Services dashboard.

<img src="/MarvinMirror/MarvinMirror/wiki/images/google/api_dashboard.png" width="250px" height="150x">

###### 3) Get the keys.
Go the 'Credentials' and create one.

<img src="/MarvinMirror/MarvinMirror/wiki/images/google/credentials.png" width="250px" height="150x">

You'll be asked about the type you need. Choose 'Service account key'

<img src="/MarvinMirror/MarvinMirror/wiki/images/google/credentials_2.png" width="250px" height="150x">

<img src="/MarvinMirror/MarvinMirror/wiki/images/google/credentials_3.png" width="250px" height="150x">

Choose the service account name and your Role will be Owner of the Project

<img src="/MarvinMirror/MarvinMirror/wiki/images/google/credentials_4.png" width="250px" height="150x">

As soon as you finish click Create json file will be downloaded to your Download folder. 

###### 6) Put the json file in the right place

Rename that file to `google_key.json` and for the needs of your mirror project place it in the `config` folder .

Also in the `.env` add the name of the project from your google_key.json("project_id"):

```
MARVIN_SPEECH_PROJECT_ID=youproject-000000
```

# Getting Gmail API key

For each API type you can create a new project (follow steps 1 and 2 in the previous section) or use the existing one.

After you chose/created a project go to the API dashboard (https://console.developers.google.com/apis/dashboard) and press 'Enable APIs and services' 

<img src="/MarvinMirror/MarvinMirror/wiki/images/google/api_console.png" width="250px" height="150x">

###### 1) Enable Gmail API

Type 'Gmail' in a search box. And then choose 'Gmail API' and click on the Enable button.

<img src="/MarvinMirror/MarvinMirror/wiki/images/google/gmail.png" width="250px" height="150x">

<img src="/MarvinMirror/MarvinMirror/wiki/images/google/gmail_enable.png" width="250px" height="150x">

You'll be forwarded automatically to the API & Services dashboard.

And then you need to go to the Creadentials menu.

<img src="/MarvinMirror/MarvinMirror/wiki/images/google/gmail_dashboard.png" width="250px" height="150x">

###### 2) Get your keys

Click on 'Create Credentials' and choose 'OAuth client ID'

<img src="/MarvinMirror/MarvinMirror/wiki/images/google/gmail_oauth.png" width="250px" height="150x">

It'll ask you to configure consent screen (so click the button).

<img src="/MarvinMirror/MarvinMirror/wiki/images/google/gmail_oauth2.png" width="250px" height="150x">

Just add the name of the project and save.

<img src="/MarvinMirror/MarvinMirror/wiki/images/google/gmail_consentscreen.png" width="150px" height="250x">

Choose: 
    - Application type (Web);
    - Project's name;
    - Add https://developers.google.com/oauthplayground as Authorized redirect URIs.

<img src="/MarvinMirror/MarvinMirror/wiki/images/google/gmail_oauth3.png" width="150px" height="250x">

You'll get your ClientID and Secter.

Add them to the `.env` together with your gmail account you'd like to receive letters from your app.

```
MARVIN_GMAIL_USER=your_mail@gmail.com
MARVIN_GMAIL_CLIENT_ID=your_id.apps.googleusercontent.com
MARVIN_GMAIL_CLIENT_SECRET=your_secret
```
###### 2) Enable OAuthplaygroung

Go to https://developers.google.com/oauthplayground and click on the Gear button.

<img src="/MarvinMirror/MarvinMirror/wiki/images/google/gmail_playground.png" width="250px" height="150x">

Fill the OAuth 2.0 configurations by choosing: 
 - Access token location uses Authorization header w/Bearer prefix;
 - Access type is Offline;
 - You use your own OAuth credentials;

 Add your ClientID and Secret and then your can press Close.

 <img src="/MarvinMirror/MarvinMirror/wiki/images/google/gmail_oauthconfig.png" width="150px" height="250x">

To select the scope put "https://mail.google.com/" into the textbox below the service scope list.

<img src="/MarvinMirror/MarvinMirror/wiki/images/google/gmail_scope.png" width="150px" height="250x">

You can get the Warning Screen. So click on Advanced and choose 'Go to Your_ProjectName(unsafe)'.

<img src="/MarvinMirror/MarvinMirror/wiki/images/google/gmail_warning.png" width="250px" height="150x">

<img src="/MarvinMirror/MarvinMirror/wiki/images/google/gmail_unsafe.png" width="250px" height="150x">

You’ll be back to the setting the AuthAPI. 
Click Exchange authorization code for tokens.

<img src="/MarvinMirror/MarvinMirror/wiki/images/google/gmail_unsafe.png" width="2s50px" height="150x">

And then copy those tokens to `.env`

```
MARVIN_GMAIL_REFRESH_TOKEN=your_refresh_token
MARVIN_GMAIL_ACCESS_TOKEN=your_access_token
```

