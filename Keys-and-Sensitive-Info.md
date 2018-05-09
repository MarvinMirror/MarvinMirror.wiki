# Google Speech API Key

[go here](https://github.com/MarvinMirror/MarvinMirror/wiki/Google-api)

# Node-js Environment Variables
Marvin's Mirror uses the Node package ["dotenv"](https://www.npmjs.com/package/dotenv). This package looks in the root of your repository (or at a specified path)for a text file simply called '.env' and appends its contents to process.env which is accessible throughout your application.

Because we use these pseudo-environment variables to access our API keys and sensitive information, the our .env file is gitignored. Simply change the name of ".env_empty" to ".env" in the root of ~/Path/To/MarvinMirror and fill in your own keys. Below are links and instructions for filling in our default dotenv variables.

### MARVIN_DB: Atlas Mongo Database Connection
### MARVIN_WEATHER: openweathermap.org API
1. Navigate to https://home.openweathermap.org/users/sign_up and create an account.
1. From your dashboard, click on the "API keys" tab.
1. Copy the default key or create a new key to copy into your .env file.
1. Locate MARVIN_WEATHER= in your .env file and copy your key string to the right side (no quotes or brackets).
### MARVIN_42: 42 School API
**_Notice: This is for students of the 42 school only. If you do not have a valid intra login, you will not be able to use the app with the [Custom 42 Features](https://github.com/MarvinMirror/MarvinMirror/wiki/Custom-42-Features) enabled._**

1. Log into your intra account.
1. Use the left-side nav bar to navigate to the 42 API page or follow this link: https://profile.intra.42.fr/oauth/applications/new.
1. Fill out the fields for creating a new application. URL and URI can be http://www.google.com.
1. Your app now has a client UID and SECRET. You will use both of these to generate your first tokens. Once the tokens are uploaded to your database, they will be automatically regenerated as necessary.
### MARVIN_FB: The Facebook API
1. Head to https://developers.facebook.com/docs/javascript/reference/FB.api to get the main documentation page for the Facebook API.
1. Click the "Get Started" button in the top-right corner and register a developer account.
1. Navigate to "Settings: Basic" on your left-hand nav menu from the developers dashboard.
1. Your Client ID and App Secret are available for you at the top of the page.
### MARVIN_SLACK: The Slack API
1. Head to https://api.slack.com/apps and sign in to your slack account
1. Click "Create New App"
1. Click on "Add features and functionality" and select functionality you want your app to have
1. Click on "Install your app to your workplace". By doing this you ask workplace's admin a permission to interact with API. This is how you generate your access token.
1. After successful completion of previous steps you are all set. OAuth Access Token is available for you in "OAuth and Permission" section. 
### MARVIN_WORDNIK: Word of the Day
1. Head to http://developer.wordnik.com/docs.html
1. Select endpoint in the section you like. For example "/words.json/wordOfTheDay" in section "words".
1. Press "Try it out!" at the bottom of expanded endpoint.
1. Voila! In the "Request URL" you get constructed curl with api_key.
### MARVIN_NEWS: Collective News API
1. Go to https://newsapi.org/, click "Get API Key" and register.
1. After successful registration API Key is available to you.
1. Click on "getting started guide" and learn about newsapi.org possibilities.
### MARVIN_GMAIL: For Marvin to Email Files (Photo booth)