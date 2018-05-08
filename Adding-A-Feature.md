### In this example, we will walk through the process of creating, styling and adding a simple (no API queries) feature to Marvin's Mirror. When someone asks Marvin, "How are you?" we want the mirror to be able to display and appropriate response with some degree of variability. We will use some hard-coded responses for each day and have Marvin randomly choose randomly from our responses for the appropriate day.
#### Quick setup
* Once your development environment is set up and all of your project dependencies have been downloaded, do a "git pull" to make sure you have the most up-to-date version of Marvin's repo. Then, create a new working branch for your feature:

`git checkout -b how_are_you`

* Create a JS file with an appropriate, informative name (camelCase preferred) in the "modules" folder:

`touch modules/howAreYou.js`

* Before getting started coding, copy the header—found in config/header.txt—into your new JS file to remain at the top of the page. Go ahead and replace the contributors with your own name.
#### Let's get some code down
* Because we will be using at least one function for DOM management that the Marvin's Mirror team has already created, let's bring in the object containing our pre-built functions:

`var manageDOM = require("../src/manageDOM");`

_The 'manageDOM' object contains functions to create the self-destructing overlay 'popup' which will display all of your feature's contents, as well as the 'array2Div' function, which takes an array and creates repeating divs with a specified class name and unique IDs_

* To be able to know what day it is, we will also be using the 'moment' package from our node modules:

`var moment = require('moment');`

* For this, I think it would be fun if we had some generic responses for every day and some responses catered specifically to certain days of the week. Before we build our function, let's initialize some variables to contain Marvin's responses:

`const responseGeneric = [];`

`const responseByDay = { "Monday": [], "Tuesday": [], ..., "Sunday": [] };`

* Within the arrays, fill in some strings that you think Marvin would say.
  * For generic, an example might be, "I think you ought to know I'm feeling very depressed."
  * For a daily response, something like: "Funny how when you think it can't possibly get any worse, it's Monday."
  * For more inspiration, just type "marvin hitchhiker's guide quotes" into google.

#### Now let's write the function: howAreYou()
_Much of our code for Marvin is written with ES6 syntax. It will not look too different from standard JavaScript syntax for our example, but please be aware of the following:_
`var functionName = (args) => {}`
_is the same as:_
`functionName(args) {}`
* Let's get our boilerplate started with creating the function and exporting it to the module's "exports" variable:

<img src="/MarvinMirror/MarvinMirror/wiki/images/tutorial/init.png" max-width="300px">

* Now let's utilize our manageDOM "buildPopup()" function to create the full screen response overlay.
  * Without an argument, the popup will last the pre-determined allotted time for the response. For development, let's start with an argument of 3000 (3sec) so that we can test repeatedly and quickly.

<img src="/MarvinMirror/MarvinMirror/wiki/images/tutorial/popup.png" max-width="300px">

* Grab the popup element with JavaScript's DOM document, create a container div for your text responses, and attach it as a child to the "popup" element.
  * Give your container its class names. I chose "sup" as in "what's up" and "center-div", because our css will place anything with a center-div class in the vertical and horizontal center of its parent div.

<img src="/MarvinMirror/MarvinMirror/wiki/images/tutorial/dom.png" max-width="300px">

---
#### This is the part of the code that will randomly pick responses. I will briefly explain the logic of the code without going into too much detail. Learning the syntax and understanding the code will be up to you!
* My approach invlolves initializing 3 variables:
  * day: A snapshot of current time from the moment.js module, formatted to the full length of the day's name.
  * dice: An integer variable to pick whether a generic or tailored-by-day response will be output.
  * rand: An integer variable to pick a random response from within the chosen array.
    * "dice" and "rand" could be one variable re-used. For my sanity, however, it's best to keep them separate.

<img src="/MarvinMirror/MarvinMirror/wiki/images/tutorial/variables.png" max-width="300px">

* The function will pick whether to choose an array from the generic or by-day arrays based on the result of "dice".
  * Because there are so many more generic responses, I opted for a 70% chance of picking from the generics.
* The last step is to pick a random response from the chosen array and use the DOM function "innerHTML" to put the text in a div.

<img src="/MarvinMirror/MarvinMirror/wiki/images/tutorial/logic.png" max-width="300px">

_"rand" is not so straightforward as "dice". We need to achieve a random (Math.random) integer from a float (Math.floor) that is a valid reference within the length of the array (Math.min)_

#### Almost there! Test your program.
* In the renderer/index.html file, add the following (or similar) to the bottom of the file.

<img src="/MarvinMirror/MarvinMirror/wiki/images/tutorial/dev-button.png" max-width="300px">

_This creates a tester button that you can use as much as you want to find bugs or help tweak your program._

## Styling
### Don't know Sass syntax? No problem; it's the same as CSS with some extra sugar. I'll step you through creating the files and compiling the stylesheet and you'll be good to go!

* Create your sass file for styling the howAreYou feature:

`touch sass/components/_howAreYou.scss`

_Note: the underscore in front of the filename is important!_

* In sass/main.scss, import your feature styling with `@import "components/howAreYou";`
* How you style is up to you. All I've done, since the text will already be centered with "center-div" is:

<img src="/MarvinMirror/MarvinMirror/wiki/images/tutorial/sass.png" max-width="300px">

* When you're ready to test your styling, compile it into Marvin's main stylesheet with the following command line code:

`npm run compile:sass`

## Voice Control
#### We have two main steps here: add a case to our command switchboard and to add an intent to wit.ai.
#### You are not authorized to add an intent to the official Marvin's Mirror. I will show you how to create intents with wit.ai if you would like to make your own mirror.
* In /src/command_execution, require the howAreYou module:

<img src="/MarvinMirror/MarvinMirror/wiki/images/tutorial/command-require.png" max-width="300px">

* In the same file: add the result.intent with the howAreYou intent.

<img src="/MarvinMirror/MarvinMirror/wiki/images/tutorial/command-intent.png" max-width="300px">

---

### Wit.ai
_This is a little bit trickier to walk through as only Marvin Mirror admins will be allowed to access the main wit.ai account for the mirror. However, the steps will be the same for you for each intent if you are developing for your own mirror._
* Go to [wit.ai](https://wit.ai) and sign in with your Github or Facebook account.
* Create or access your mirror project. The first time you sign in, you will have to create and name an app for wit.ai to remember.
<img src="/MarvinMirror/MarvinMirror/wiki/images/tutorial/command-intent.png" max-width="300px">
* 

---
### Final Notes:
* Don't forget to remove your dev button for testing.
* Also, remember to reset your popup build to no arguments: `manageDOM.buildPopup();`
* This is one implementation of what can be done a thousand ways. Features are easy to add