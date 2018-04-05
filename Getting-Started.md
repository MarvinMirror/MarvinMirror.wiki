Marvin's Mirror is available to everyone to download and use. All student-related features will be unavailable for use by the general public outside of 42. Setup does require users to get their own API keys and create the necessary config and .env files.

****Before you purchase and set up the hardware, first make sure you understand the process of getting your own API keys and can successfully run the program from your Mac computer.****

# Setting up the Repo
#### Install Node.js and npm with [Homebrew](https://brew.sh/)
```
brew install node
brew update
brew upgrade node
```

#### Clone Mirror repo
```
git clone https://github.com/MarvinMirror/MarvinMirror.git
cd MarvinMirror
```
#### Update npm packages
```
sudo npm install --unsafe-perm=true
```
Marvin and all dependencies should now be installed!

Last step in setup to be able to launch Marvin is to [create your config/google_key.json file](https://github.com/MarvinMirror/MarvinMirror/wiki/Keys-and-Sensitive-Info#google-speech-api-key) and [create and fill your .env file](https://github.com/MarvinMirror/MarvinMirror/wiki/Keys-and-Sensitive-Info#node-js-environment-variables).