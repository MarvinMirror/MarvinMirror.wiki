# Google Speech API Key

# Node-js Environment Variables
Marvin's Mirror uses the Node package ["dotenv'](https://www.npmjs.com/package/dotenv). This package looks in the root of your repository (or at a specified path)for a text file simply called '.env' and appends its contents to process.env which is accessible throughout your application.

Because we use these pseudo-environment variables to access our API keys and sensitive information, the our .env file is gitignored. Simply change the name of ".env_empty" to ".env" in the root of ~/Path/To/MarvinMirror and fill in your own keys. Below are links and instructions for filling in our default dotenv variables.

### MARVIN_DB: Atlas Mongo Database Connection
### MARVIN_WEATHER: openweathermap.org API
1. Navigate to (https://home.openweathermap.org/users/sign_up) and create an account.
1. From your dashboard, click on the "API keys" tab.
1. Copy the default key or create a new key to copy into your .env file.
1. Locate MARVIN_WEATHER= in your .env file and copy your key string to the right side (no quotes or brackets).
### MARVIN_42: 42 School API
### MARVIN_FB: The Facebook API
### MARVIN_SLACK: The Slack API
### MARVIN_WORDNIK: Word of the Day
### MARVIN_NEWS: Collective News API
### MARVIN_GMAIL: For Marvin to Email Files (Photo booth)