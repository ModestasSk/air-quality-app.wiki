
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
* GET Nearest City api.airvisual.com/v2/nearest_city?key={{YOUR_API_KEY}}](api.airvisual.com/v2/nearest_city?key={{YOUR_API_KEY}})
* GET specified city data api.airvisual.com/v2/states?country={{COUNTRY_NAME}}&key={{YOUR_API_KEY}}
* GET all cities in a country api.airvisual.com/v2/states?country={{COUNTRY_NAME}}&key={{YOUR_API_KEY}}
* GET supported stations in a city api.airvisual.com/v2/stations?city={{CITY_NAME}}&state={{STATE_NAME}}&country={{COUNTRY_NAME}}&key={{YOUR_API_KEY}}
* GET specified station data api.airvisual.com/v2/station?station={{STATION_NAME}}&city={{CITY_NAME}}&state={{STATE_NAME}}&country={{COUNTRY_NAME}}&key={{YOUR_API_KEY}}

### URI
* /states?country={{COUNTRY_NAME}}&key={{YOUR_API_KEY}}
* /nearest_city?key={{YOUR_API_KEY}}
* /nearest_city?lat={{LATITUDE}}&lon={{LONGITUDE}}&key={{YOUR_API_KEY}}
* /stations?city={{CITY_NAME}}&state={{STATE_NAME}}&country={{COUNTRY_NAME}}&key={{YOUR_API_KEY}}
* /station?station={{STATION_NAME}}&city={{CITY_NAME}}&state={{STATE_NAME}}&country={{COUNTRY_NAME}}&key={{YOUR_API_KEY}}
* /v2/nearest_station?lat={{LATITUDE}}&lon={{LONGITUDE}}&key={{YOUR_API_KEY}}
* 400 - Error when the country or its city is not found
* 500 - Internal server error
# UI definition
## UI structure definition 
* Main window will have an simple UI in which you can only see your current locations air quality index, city name, additional stats and a date when it was last updated. You can expand the view and view the rest of the cities that are in the same country.
## Views
* -https://wireframe.cc/r7Twmy 
* -https://wireframe.cc/xCJv24 