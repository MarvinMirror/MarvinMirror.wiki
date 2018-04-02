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

Last step in setup to be able to launch Marvin is to create your config/google_key.json file and create and fill your .env file.

# Adding a Feature