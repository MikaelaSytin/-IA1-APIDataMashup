# Countries + Capital Weather Viewer

# Project Description
This project shows a list of countries with their capital cities and the current weather in those capitals. I wanted to connect country data with live weather information, so I built a simple app that fetches both datasets, joins them together, and displays them in one table. It also includes a loading state, error handling, and a retry button so the page never just stays blank.

# APIs Used
- REST Countries — [https://restcountries.com/](https://restcountries.com/)  
  Used to get country name, flag, population, region, and capital coordinates.
- Open-Meteo — [https://open-meteo.com/](https://open-meteo.com/)  
  Used to get current temperature and wind speed based on the capital city’s latitude/longitude.

Both APIs are free and do not require an API key.

# How to Set Up and Run Locally
1. Download or clone this repository.  
2. Open `index.html` in any modern browser. (No installation or server required.)  
3. Select a region (or leave it on “All”), choose how many countries to show, and click Fetch & Join.  
4. Wait a few seconds while it loads. If something goes wrong, an error message will appear with a retry button.

# How the Data Join Works
The join uses the capital’s coordinates from REST Countries (`capitalInfo.latlng`) as the key to call Open-Meteo. For example:
    Country: France
    Capital: Paris
    Coordinates: [48.86, 2.35]

    - Call Open-Meteo with those coordinates
    - Get weather data (e.g., temperature: 18°C, wind: 2.8 m/s)
    - Combine country info + weather into one row


A computed field is also added — the app calculates a temperature category (Cold, Cool, Warm, or Hot) and shows how far the temperature is from 20°C.

# Known Limitations
- Only shows countries that have a capital and valid coordinates.
- Weather data may occasionally be unavailable if Open-Meteo is down.
- If too many requests are made, the APIs might rate-limit (HTTP 429), and the app will stop further requests and display a message.

# AI Usage Note
I used AI (ChatGPT) only to help me write and organize the code more efficiently. I personally found the APIs, planned the project, and decided how the data should be connected and displayed.