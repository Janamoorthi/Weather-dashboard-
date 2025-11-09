Weather Dashboard

A clean, simple, and responsive web application to check the current weather and 7-day forecast for any city in the world. This project is built with plain HTML, Tailwind CSS, and vanilla JavaScript, and it uses the free Open-Meteo API, which requires no API key.
Features

City Search: Find weather information for any city.

Current Weather: Displays the current temperature, "feels like" temperature, humidity, wind speed, and a weather description.

7-Day Forecast: Shows the high and low temperatures, weather icon, and description for the next seven days.

Responsive Design: The layout adapts smoothly to mobile, tablet, and desktop screens.

No API Key Needed: Uses the Open-Meteo API, which is free and does not require user sign-up or API key management.

Error Handling: Provides user-friendly error messages for invalid city names.

Loading State: Shows a loading spinner while fetching data.

How to Use

Since this is a single-file application, there is no installation or build process required.

Download: Save the weather_dashboard.html file to your local machine.

Open: Open the weather_dashboard.html file directly in any modern web browser (like Chrome, Firefox, Safari, or Edge).

Search: Use the search bar to type in a city name and press "Search" or hit Enter.

Technology Stack.

HTML: Provides the basic structure for the web page.

Tailwind CSS: Used for all styling and layout. The utility classes are loaded via a CDN link in the <head> for simplicity.

Vanilla JavaScript: Handles all application logic, including:

Fetching data from APIs (fetch).

Handling user input and events..

Dynamically updating the DOM to display weather data.

APIs Used.

This project relies entirely on the Open-Meteo API:

Geocoding API: Used to convert a city name (e.g., "London") into geographical coordinates (latitude and longitude).
Forecast API: Used to fetch current and daily weather data for the coordinates returned by the geocoding API.