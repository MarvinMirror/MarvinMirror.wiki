### In this example, we will walk through the process of creating, styling and adding a simple (no API queries) feature to Marvin's Mirror. When someone asks Marvin, "How are you?" we want the mirror to be able to display and appropriate response with some degree of variability. We will use some hard-coded responses for each day and have Marvin randomly choose randomly from our responses for the appropriate day.
#### Quick setup
* Once your development environment is set up and all of your project dependencies have been downloaded, do a "git pull" to make sure you have the most up-to-date version of Marvin's repo. Then, create a new working branch for your feature:

`git checkout -b how_are_you`

* Create a JS file with an appropriate, informative name (camelCase preferred) in the "modules" folder:

`touch modules/howAreYou.js`

* Before getting started coding, copy the header—found in config/header.txt—into your new JS file to remain at the top of the page. Go ahead and replace the contributors with your own name.
#### Let's get some code down
* Because we will be using at least one function for DOM management that the Marvin's Mirror team has already created, let's bring in the object containing our pre-built functions:

`const manageDOM = require("../src/manageDOM");`

_The 'manageDOM' object contains functions to create the self-destructing overlay 'popup' which will display all of your feature's contents, as well as the 'array2Div' function, which takes an array and creates repeating divs with a specified class name and unique IDs_

* To be able to know what day it is, we will also be using the 'moment' package from our node modules:

`const moment = require('moment');`

* For this, I think it would be fun if we had some generic responses for every day and some responses catered specifically to certain days of the week. Before we build our function, let's initialize some variables to contain Marvin's responses:

`const responseGeneric = [];`

`const responseByDay = { "Monday": [], "Tuesday": [], ..., "Sunday": [] };`

* Within the arrays, fill in some strings that you think Marvin would say.
  * For generic, an example might be, "I think you ought to know I'm feeling very depressed."
  * For a daily response, something like: "Funny how when you think it can't possibly get any worse, it's Monday."
  * For more inspiration, just type "marvin hitchhiker's guide quotes" into google.