## Help
The help feature is essential to make the use of Marvin more intuitive. If a curious user stands in front of the mirror for more than a minute, he or she will be prompted to query Marvin with "What can you do?"

Each time this query is made, Marvin will choose a random array of seven features with their "intents" and an example query to access that feature.

<img src="/MarvinMirror/MarvinMirror/wiki/images/screenshots/help1.png" width="300px" height="532px">
<img src="/MarvinMirror/MarvinMirror/wiki/images/screenshots/help2.png" width="300px" height="532px">

## Local Time
We thought it would be easy and handy to add a local time feature. Simply ask Marvin, "What time is it in [city, country]?" and Marvin will source the information from http://api.geonames.org.

<img src="/MarvinMirror/MarvinMirror/wiki/images/screenshots/localtime.png" width="300px" height="532px">

## Weather and Forecast
Thanks to http://openweathermaps.org, Marvin is able to get all of his weather and forecast information from one easy API. For both weather and forecast, we query http://api.geonames.org to get accurate latitude and longitude for almost any city on the planet and then query the openweathermaps API for weather information. The user may specify the weather information be displayed in Celsius (default is Fahrenheit) if desired.

For weather, we are provided current climate and conditions for the queried location (Fremont, California is default). Ask Marvin, "What is the weather like in [city, country]?"

<img src="/MarvinMirror/MarvinMirror/wiki/images/screenshots/weather.png" width="300px" height="532px">


For the forecast, openweathermaps provides us with weather projections at 3-hour increments for the upcoming 120 hours. Marvin will grab weather information from between 1300hrs and 1600hrs local time and project a corresponding array of temperatures and weather icons to the screen. Ask Marvin, "Show me the forecast for [city, country]."

<img src="/MarvinMirror/MarvinMirror/wiki/images/screenshots/forecast1.png" width="300px" height="532px">
<img src="/MarvinMirror/MarvinMirror/wiki/images/screenshots/forecast2.png" width="300px" height="532px">

## News
In case anyone would like a quick update of current events, we added a news-blurb feature to Marvin from sources we thought our users might find relevant. Marvin queries the API at https://newsapi.org to retrieve headlines from Wired, CNN, TechCrunch, BBC News, and Mashable and displays the results to the screen.

<img src="/MarvinMirror/MarvinMirror/wiki/images/screenshots/news.png" width="300px" height="532px">

## Word of the Day
<img src="/MarvinMirror/MarvinMirror/wiki/images/screenshots/WOD.png" width="300px" height="532px">

## Wikipedia
<img src="/MarvinMirror/MarvinMirror/wiki/images/screenshots/wikiDefinition.png" width="300px" height="532px">

## Photo Booth
## Authors
<img src="/MarvinMirror/MarvinMirror/wiki/images/screenshots/authors.png" width="300px" height="532px">
