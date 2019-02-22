
[API Documentation](https://api-docs.airvisual.com/)
## Entity
* WeatherQuality
* ID - country name (string)
* Creation Date - Gets the date from when were the statistics recorder by the weather station.
* Attributes: City (String), TimeStamp (String), WQAttributes (Air Quality Index, temperature, humidity, wind speed, wind direction, weather icon)
## Restrictions
* City: Length 100
* Timestamp in correct format
* Humidity: 0-100
* Temperature: -50 - 50
* Wind Direction: 0-3
* Wind speed: 0-120 m/s

# API definition
##  5 Methods used:
* Get specified city data
* List supported stations in a city
* Get specified station data
* Nearest city [api.airvisual.com/v2/nearest_city?key={{YOUR_API_KEY}}](api.airvisual.com/v2/nearest_city?key={{YOUR_API_KEY}})
* All cities in a country [api.airvisual.com/v2/states?country={{COUNTRY_NAME}}&key={{YOUR_API_KEY}}](api.airvisual.com/v2/states?country={{COUNTRY_NAME}}&key={{YOUR_API_KEY}})
* HTTP Methods: GET Nearest City, GET all cities in a country, GET specific city data
* 400 Error when the country or its city is not found
* 500 -
# UI definition
## UI structure definition 
* Main window will have an simple UI in which you can only see your current locations air quality index, city name, additional stats and a date when it was last updated. You can expand the view and view the rest of the cities that are in the same country.
## Views
* -https://wireframe.cc/r7Twmy 
* -https://wireframe.cc/xCJv24 