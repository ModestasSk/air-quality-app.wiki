
[API Documentation](https://api-docs.airvisual.com/)
## Entity
* WeatherQuality
* ID - country name (string)
* Creation Date - timestamp
* Attributes: City (String), TimeStamp (String), WQAttributes (Air Quality Index(int), temperature(float), humidity(int), wind speed(float), wind direction(int), weather icon(String))
## Restrictions
* City: Length 100
* Timestamp in "2017-08-15T12:00:00.000Z" format
* Humidity: 0-100
* Temperature: -50 - 50
* Wind Direction: 0-3
* Wind speed: 0-120 m/s

# API definition
##  5 HTTP Methods used:
* GET Nearest City - /v2/nearest_city?key={{YOUR_API_KEY}}
* GET specified city data - /v2/states?country={{COUNTRY_NAME}}&key={{YOUR_API_KEY}}
* GET all cities in a country - /v2/states?country={{COUNTRY_NAME}}&key={{YOUR_API_KEY}}
* GET supported stations in a city - /v2/stations?city={{CITY_NAME}}&state={{STATE_NAME}}&country={{COUNTRY_NAME}}&key={{YOUR_API- EY}}
* GET specified station data - /v2/station?station={{STATION_NAME}}&city={{CITY_NAME}}&state={{STATE_NAME}}&country={{COUNT- _NAME}}&key={{YOUR_API_KEY}}
Issimti nenorimas salis is saraso.
* 400 - Error when the country or its city is not found
* 500 - Internal server error
# UI definition
## UI structure definition 
* Main window will have an simple UI in which you can only see your current locations air quality index, city name, additional stats and a date when it was last updated. You can expand the view and view the rest of the cities that are in the same country.
## Views
* -https://wireframe.cc/r7Twmy 
* -https://wireframe.cc/xCJv24 

## Screenshots
* [Frontpage, with nearest city data, like aqius, humidity, wind speed etc...](https://gyazo.com/30b5c24bfe8be2c04781111c3f7a9a73)
* [Bottom of frontpage, List of countries](https://gyazo.com/618a80af74982875e60f63714b5bf063)
* [Different countries support ](https://gyazo.com/1f15a109ef135c46c995885132ab809c)
* [CSS magic](https://gyazo.com/96dbc689df9d7e87fb3271d10b45f6b0)
* [Youtube](https://www.youtube.com/watch?v=lX_7f45q12g)