# Help
The help feature is essential to make the use of Marvin more intuitive. If a curious user stands in front of the mirror for more than a minute, he or she will be prompted to query Marvin with "What can you do?"

Each time this query is made, Marvin will choose a random array of seven features with their "intents" and an example query to access that feature.

<img src="/MarvinMirror/MarvinMirror/wiki/images/screenshots/help1.png" width="300px" height="532px">
<img src="/MarvinMirror/MarvinMirror/wiki/images/screenshots/help2.png" width="300px" height="532px">

# Local Time
We thought it would be easy and handy to add a local time feature. Simply ask Marvin, "What time is it in [city, country]?" and Marvin will source the information from http://api.geonames.org.

<img src="/MarvinMirror/MarvinMirror/wiki/images/screenshots/localtime.png" width="300px" height="532px">

# Weather and Forecast
Thanks to http://openweathermaps.org, Marvin is able to get all of his weather and forecast information from one easy API. For both weather and forecast, we query http://api.geonames.org to get accurate latitude and longitude for almost any city on the planet and then query the openweathermaps API for weather information. The user may specify the weather information be displayed in Celsius (default is Fahrenheit) if desired.

For weather, we are provided current climate and conditions for the queried location (Fremont, California is default). Ask Marvin, "What is the weather like in [city, country]?"

<img src="/MarvinMirror/MarvinMirror/wiki/images/screenshots/weather.png" width="300px" height="532px">


For the forecast, openweathermaps provides us with weather projections at 3-hour increments for the upcoming 120 hours. Marvin will grab weather information from between 1300hrs and 1600hrs local time and project a corresponding array of temperatures and weather icons to the screen. Ask Marvin, "Show me the forecast for [city, country]."

<img src="/MarvinMirror/MarvinMirror/wiki/images/screenshots/forecast1.png" width="300px" height="532px">
<img src="/MarvinMirror/MarvinMirror/wiki/images/screenshots/forecast2.png" width="300px" height="532px">

# News
In case anyone would like a quick update of current events, we added a news-blurb feature to Marvin from sources we thought our users might find relevant. Marvin queries the API at https://newsapi.org to retrieve headlines from Wired, CNN, TechCrunch, BBC News, and Mashable and displays the results to the screen. For a news update, just ask Marvin, "What's in the news?"

<img src="/MarvinMirror/MarvinMirror/wiki/images/screenshots/news.png" width="300px" height="532px">

# Word of the Day
For the Word of the Day, Marvin reaches out to the API at http://developer.wordnik.com for a daily word and definition. A fun, easy feature to build and implement. Ask Marvin, "What's the word of the day?"

<img src="/MarvinMirror/MarvinMirror/wiki/images/screenshots/WOD.png" width="300px" height="532px">

# Wikipedia
We thought it would be useful to have a feature that a user could use over and over again, with just one intent attached to any "attribute" the user would like to know more about. Marvin queries the API at https://en.wikipedia.org/w/api.php to grab the requested information for the user. It's a simple as asking Marvin, "What is [subject]?"

<img src="/MarvinMirror/MarvinMirror/wiki/images/screenshots/wikiDefinition.png" width="300px" height="532px">

# Calendar
Shows a calendar for the month, week or a day, depending on user's request.

We are using “FullCalendar” - a jQuery plugin that provides a full-sized, drag & drop calendar.
More detailed information on FullCalendar plugin is here: https://fullcalendar.io/.
The drag & drop functionality is not being used at all since the mirror is only voice control.
Data for the calendar of events is retrieved from the 42 API.
The default view for the Calendar is current month.
It's a simple as asking Marvin, "Show me the calendar”, “Show me the calendar for the next week”, “Show me the calendar for [date]".

<insert photo here>

# Photo Booth
# Authors
In case the users would like to know who came up with the idea for the mirror personal assistant, we added a feature to showcase our wonderful countenances (as well as an idea of our variety of birthplaces). You can try "Who made you?" or, for a little more fun, "Who's your daddy?"

<img src="/MarvinMirror/MarvinMirror/wiki/images/screenshots/authors.png" width="300px" height="532px">
