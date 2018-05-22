# Log in to Google Cloud Console

For using Google Cloud APIs (in our project we used it for speech recognition and for sending pictures by email) you'll need to sign up to https://cloud.google.com/ with your Google credentials.


If you are doing it for the first time you'll see something like this:

<img src="/MarvinMirror/MarvinMirror/wiki/images/google/sign_up.png" width="400px" height="200px">


Follow the instructions for TRY IT FOR FREE ($300 for 12 month for trying any Google API feature is pretty cool:). And do not forget to change Account type to Individual while filling the form.

:exclamation: Remember, you'll need to have creadit card ready :exclamation:

At the end you'll see something like this: 

<img src="/MarvinMirror/MarvinMirror/wiki/images/google/free.png" width="300px" height="150x">

# Getting Speech API key

###### 1) First, let's create a new project. 
Click on the drop-down Project menu.

<img src="/MarvinMirror/MarvinMirror/wiki/images/google/project_1.png" width="300px" height="150x">

And then add a new one with self_explanatory name.

<img src="/MarvinMirror/MarvinMirror/wiki/images/google/project_2.png" width="300px" height="150x">

<img src="/MarvinMirror/MarvinMirror/wiki/images/google/project_3.png" width="250px" height="150x">

It'll take for about a minute to appear on your Project list. 

###### 2) So change your project from 'My First Project' to the newly created one. 

You'll see Console Panel.

Next stop is APIs & Services Console. 

<img src="/MarvinMirror/MarvinMirror/wiki/images/google/console_screen.png" width="250px" height="150x">

###### 3) To enable or choose APIs for your click on 'Library' or 'Enable APIs and services'

<img src="/MarvinMirror/MarvinMirror/wiki/images/google/api_console.png" width="250px" height="150x">

Type 'Speech' in a search box. And then choose 'Cloud Speech API' and click on the Enable button.

<img src="/MarvinMirror/MarvinMirror/wiki/images/google/library.png" width="250px" height="150x">

After enabling it you'll ba able to finally get the key.

<img src="/MarvinMirror/MarvinMirror/wiki/images/google/speech_api.png" width="250px" height="150x">

You'll be forwarded automatically to the API & Services dashboard.

<img src="/MarvinMirror/MarvinMirror/wiki/images/google/api_dashboard.png" width="250px" height="150x">

###### 4) Now it's time to find the keys.
Go the 'Credentials' and create one.

<img src="/MarvinMirror/MarvinMirror/wiki/images/google/credentials.png" width="250px" height="150x">

You'll be asked about the type you need. Choose 'Service account key'

<img src="/MarvinMirror/MarvinMirror/wiki/images/google/credentials_2.png" width="250px" height="150x">

<img src="/MarvinMirror/MarvinMirror/wiki/images/google/credentials_3.png" width="250px" height="150x">

Choose the service account name and your Role will be Owner of the Project

<img src="/MarvinMirror/MarvinMirror/wiki/images/google/credentials_4.png" width="250px" height="150x">

As soon as you finish click Create json file will be downloaded to your Download folder. 

###### 5) Now you'll need to put that info in the proper place inside your project directory.

Rename that file to `google_key.json` and for the needs of your mirror project place it in the `config` folder .

Also in the `.env` you'll add the name of the project from your google_key.json("project_id"):

```
MARVIN_SPEECH_PROJECT_ID=youproject-000000
```





