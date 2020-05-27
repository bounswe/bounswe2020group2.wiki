# API documentation and URL
URL: [Practice App](http://ec2-18-208-120-34.compute-1.amazonaws.com/) 
http://ec2-18-208-120-34.compute-1.amazonaws.com/
### GET /api/getConvertedPrice
Finds the currency of the country that given IP belongs to, converts the given price to that currency using exchange rates at the moment of the request.

**Parameters:**
* **ip**: any valid ip adress
* **price**: a number representing the price
* **srcCurrency**: a currency code representing the currency of the **price**

**Response:**
Responses in JSON. With the following information:
* **price**: a number representing the converted price
* **currency**: a currency code representing the currency of the **price**

### GET /api/getLocationInfo
Given longitude and latitude information, returns currency, language and country information corresponding to that location.

**Parameters:**
* **lat**: latitude 
* **lng**: longitude

**Response:**
Responses in JSON. With the following information:
* **valid**: validity of the response
* **country**: name of the country that the given location belongs to
* **currency**: a dictionary containing:
  * **symbol**: symbol of the currency of the country that the given location belongs to
  * **code**: code of the currency of the country that the given location belongs to
  * **name**: currency of the country that the given location belongs to
* **language**: a dictionary containing:
  * **name**: language of the country that the given location belongs to
  * **code**: language code of the of the country that the given location belongs to

### GET /api/getStatistics
Responses with recent statistics related to Covid-19 pandemic for the given country.

**Parameters:**
* **country**: name of the country

**Response:**
Responses in JSON. With the following information:
* **answered**: validity of the response
* **deathToll**: death toll for the given country
* **recovery**: total number of recovered for the given country
* **infection**: total number of infected for the given country

### GET /api/getCountriesWithMaxDeaths
Responses with names and death tolls of the ten countries with the highest death toll of Covid-19 in the world.

**Response:**
Responses in JSON. With the following information:
* **keys**: an ordered list of country names
* **values**: an ordered list of death tolls

### GET /api/getRedditData
Collects titles and permalinks of top 10 posts from a given subreddit name.

**Parameters:**
* **country**: name of the country(or any subreddit)

**Response:**
Responses in JSON. With the following information:
* **answered**: validity of the response
* **posts**: a list of top 10 posts where each element of the list is a dictionary with the keys:
  * **title**: title of the post
  * **permalink**: permalink of the post

### GET /api/getTranslation
Using a country code, translates the given text to the language spoken in that country.

**Parameters:**
* **text**: text to be translated
* **sl**: name of language that the text is written in
* **countryCode**: country code of the country(iso code of target language of the translation) 

**Response:**
Responses in JSON. With the following information:
* **answered**: validity of the response
* **sourceLanguage**: name of language of the input text
* **translation**: translated text
